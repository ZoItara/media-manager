```dataviewjs
const FOLDER = "Attachments"; // change to your media folder
const PAGE_SIZE = 60;
const BATCH_SIZE = 50; // number of notes read at once

const IMAGE_EXTENSIONS = new Set([
    "png", "jpg", "jpeg", "gif", "webp", "svg", "avif"
]);

// Properties (YAML) that can reference a file.
const MEDIA_PROPERTIES = new Set([
    "cover", "image", "images", "banner", "thumbnail", "poster",
    "file", "document", "documents", "pdf", "pdfs",
    "attachment", "attachments", "receipt"
]);

const collator = new Intl.Collator("en");
const byNameAsc = (a, b) => collator.compare(a.name, b.name);
const byStat = (key, direction) => (a, b) =>
    direction * ((a.stat[key] || 0) - (b.stat[key] || 0)) || byNameAsc(a, b);

const SORT_OPTIONS = {
    "name-asc": ["Name (A–Z)", byNameAsc],
    "name-desc": ["Name (Z–A)", (a, b) => byNameAsc(b, a)],
    "size-asc": ["Size (small–large)", byStat("size", 1)],
    "size-desc": ["Size (large–small)", byStat("size", -1)],
    "ctime-desc": ["Added (newest first)", byStat("ctime", -1)],
    "ctime-asc": ["Added (oldest first)", byStat("ctime", 1)],
    "mtime-desc": ["Modified (newest first)", byStat("mtime", -1)],
    "mtime-asc": ["Modified (oldest first)", byStat("mtime", 1)]
};

// ==========================================
// HELPERS
// ==========================================

const normalize = value =>
    String(value ?? "")
        .replace(/\\/g, "/")
        .replace(/^\/+|\/+$/g, "")
        .trim();

function createElement(tag, className = "", text) {
    const element = document.createElement(tag);
    if (className) element.className = className;
    if (text !== undefined) element.textContent = text;
    return element;
}

function createButton(text, onClick, active = false) {
    const button = createElement(
        "button",
        active ? "media-gallery-button active" : "media-gallery-button",
        text
    );
    button.addEventListener("click", onClick);
    return button;
}

function formatFileSize(bytes) {
    if (bytes < 1024) return `${bytes} B`;

    const units = ["KB", "MB", "GB"];
    let size = bytes / 1024;
    let unit = 0;

    while (size >= 1024 && unit < units.length - 1) {
        size /= 1024;
        unit++;
    }

    return `${size.toLocaleString("en-US", {
        maximumFractionDigits: unit === 2 ? 2 : 1
    })} ${units[unit]}`;
}

const openPath = path => app.workspace.openLinkText(path, "", false);

// ==========================================
// FILE CATALOGS
// ==========================================

const createCatalog = isImage => ({
    isImage,
    files: [],
    byPath: new Map(),
    usedBy: new Map()
});

const imageCatalog = createCatalog(true);
const pdfCatalog = createCatalog(false);
const catalogs = [imageCatalog, pdfCatalog];
const filesByName = new Map();

// Also runs on "Rescan", so new and deleted files are picked up.
function loadFiles() {
    filesByName.clear();

    for (const catalog of catalogs) {
        catalog.files = [];
        catalog.byPath.clear();
        catalog.usedBy.clear();
    }

    for (const file of app.vault.getFiles()) {
        const path = normalize(file.path);
        if (!path.startsWith(FOLDER + "/")) continue;

        const extension = file.extension.toLowerCase();
        const catalog = IMAGE_EXTENSIONS.has(extension) ? imageCatalog
            : extension === "pdf" ? pdfCatalog
            : null;
        if (!catalog) continue;

        catalog.files.push(file);
        catalog.byPath.set(path, file);

        const name = file.name.toLowerCase();
        if (!filesByName.has(name)) filesByName.set(name, []);
        filesByName.get(name).push(file);
    }
}

// ==========================================
// RESOLVING REFERENCES
// ==========================================

function markUsed(file, sourcePath) {
    const path = normalize(file.path);

    for (const catalog of catalogs) {
        if (!catalog.byPath.has(path)) continue;
        if (!catalog.usedBy.has(path)) catalog.usedBy.set(path, new Set());
        catalog.usedBy.get(path).add(sourcePath);
    }
}

function cleanReference(reference) {
    return String(reference ?? "")
        .trim()
        .replace(/^!?\[\[|\]\]$/g, "")
        .split("|")[0]
        .split("#")[0]
        .replace(/\\+$/, "") // \| inside tables
        .replace(/^<|>$/g, "")
        .trim();
}

// Returns true if the reference was found.
function resolveTarget(target, sourcePath) {
    const resolved = app.metadataCache.getFirstLinkpathDest(target, sourcePath);

    if (resolved) {
        markUsed(resolved, sourcePath);
        return true;
    }

    const path = normalize(target);

    if (path.includes("/")) {
        const exact =
            imageCatalog.byPath.get(path) || pdfCatalog.byPath.get(path);
        if (exact) markUsed(exact, sourcePath);
        return Boolean(exact);
    }

    const matches = filesByName.get(path.toLowerCase()) || [];
    for (const file of matches) markUsed(file, sourcePath);
    return matches.length > 0;
}

function resolveReference(reference, sourcePath) {
    const target = cleanReference(reference);
    if (!target || /^(https?:|data:|file:)/i.test(target)) return;
    if (resolveTarget(target, sourcePath)) return;

    // Markdown links often encode spaces as %20.
    if (target.includes("%")) {
        try {
            resolveTarget(decodeURIComponent(target), sourcePath);
        } catch {
            // A literal % in the name: nothing to decode.
        }
    }
}

// ==========================================
// SCANNING CONTENT
// ==========================================

const WIKI_LINK = /\[\[([^\]]+)\]\]/g;
// Links and images, including parentheses: photo (1).png
const MARKDOWN_LINK =
    /\]\(\s*(<[^<>\n]+>|(?:[^()\n]|\((?:[^()\n]|\([^()\n]*\))*\))+)\)/g;
const HTML_REFERENCE =
    /<(?:img|a|iframe|embed|object)\b[^>]*?\s(?:src|href|data)=(?:"([^"]+)"|'([^']+)')/gi;

// Collect first, so each reference is resolved only once per note.
function collectFromText(text, references) {
    for (const match of text.matchAll(WIKI_LINK)) {
        references.add(match[1]);
    }

    for (const match of text.matchAll(MARKDOWN_LINK)) {
        // Strip an optional title: (photo.png "Title")
        references.add(match[1].trim().replace(/\s+(["'])[^"']*\1$/, ""));
    }

    for (const match of text.matchAll(HTML_REFERENCE)) {
        references.add(match[1] ?? match[2]);
    }
}

function collectFromProperties(value, references, isMedia = false) {
    if (typeof value === "string") {
        if (isMedia) references.add(value);
    } else if (value && typeof value === "object") {
        for (const [key, child] of Object.entries(value)) {
            collectFromProperties(
                child,
                references,
                isMedia || MEDIA_PROPERTIES.has(key.toLowerCase())
            );
        }
    }
}

async function scanFile(file) {
    const content = await app.vault.cachedRead(file);
    const references = new Set();

    if (file.extension === "canvas") {
        try {
            for (const node of JSON.parse(content || "{}").nodes ?? []) {
                if (node.file) references.add(node.file);
                if (node.background) references.add(node.background);
                if (node.text) collectFromText(node.text, references);
            }
        } catch (error) {
            console.warn("Could not read canvas:", file.path, error);
        }
    } else {
        const cache = app.metadataCache.getFileCache(file);

        collectFromText(content, references);
        collectFromProperties(cache?.frontmatter, references);

        for (const embed of cache?.embeds ?? []) {
            references.add(embed.link);
        }
    }

    for (const reference of references) {
        resolveReference(reference, file.path);
    }
}

async function scanVault() {
    loadFiles();

    const sources = app.vault.getFiles().filter(file =>
        file.extension === "md" || file.extension === "canvas"
    );

    for (let i = 0; i < sources.length; i += BATCH_SIZE) {
        await Promise.all(sources.slice(i, i + BATCH_SIZE).map(scanFile));
    }
}

// ==========================================
// THUMBNAILS
// ==========================================

// Large images are shown downscaled for smoother scrolling.
// Thumbnails are kept in memory until Obsidian is closed.
const THUMB_WIDTH = 480;
const THUMB_MIN_BYTES = 200 * 1024;
const thumbnails = (window.mediaGalleryThumbnails ??= new Map());
let thumbnailQueue = Promise.resolve();

async function createThumbnail(file) {
    const data = await app.vault.readBinary(file);
    const bitmap = await createImageBitmap(new Blob([data]), {
        resizeWidth: THUMB_WIDTH,
        resizeQuality: "medium"
    });
    const canvas = createElement("canvas");
    canvas.width = bitmap.width;
    canvas.height = bitmap.height;
    canvas.getContext("2d").drawImage(bitmap, 0, 0);
    bitmap.close();

    const blob = await new Promise(done =>
        canvas.toBlob(done, "image/webp", 0.8)
    );
    if (!blob) throw new Error("No thumbnail created");
    return URL.createObjectURL(blob);
}

function showImage(image, file) {
    const original = app.vault.getResourcePath(file);
    const extension = file.extension.toLowerCase();

    // Keep SVGs, GIFs (animation) and small files as they are.
    if (["svg", "gif"].includes(extension) || file.stat.size < THUMB_MIN_BYTES) {
        image.src = original;
        return;
    }

    const key = `${file.path}|${file.stat.mtime}`;

    if (thumbnails.has(key)) {
        image.src = thumbnails.get(key);
        return;
    }

    // One at a time, so the page stays responsive.
    thumbnailQueue = thumbnailQueue.then(async () => {
        if (!image.closest(".media-gallery")) return; // page has changed

        try {
            if (!thumbnails.has(key)) {
                thumbnails.set(key, await createThumbnail(file));
            }
            image.src = thumbnails.get(key);
        } catch (error) {
            console.warn("Thumbnail failed:", file.path, error);
            image.src = original;
        }
    });
}

// ==========================================
// BUILDING THE GALLERY
// ==========================================

function createGallery(catalog, refresh) {
    const { isImage } = catalog;
    const noun = isImage ? "images" : "PDFs";
    const emptyNoun = isImage ? "images" : "PDF files";

    let showUnused = false;
    let currentPage = 0;
    let sortMode = "ctime-desc";
    let visibleFiles = []; // filtered and sorted

    const container = createElement("section", "media-gallery-section");
    const status = createElement("div", "media-gallery-status");
    const controls = createElement("div", "media-gallery-controls");
    const navigation = createElement("div", "media-gallery-navigation");
    const pageLabel = createElement("span", "media-gallery-page");
    const grid = createElement("div", "media-gallery");

    const unusedButton = createButton("Unused", () => setFilter(true));
    const usedButton = createButton("Used", () => setFilter(false), true);
    const sortSelect = createElement("select", "media-gallery-sort");

    for (const [value, [label]] of Object.entries(SORT_OPTIONS)) {
        const option = createElement("option", "", label);
        option.value = value;
        sortSelect.appendChild(option);
    }

    sortSelect.value = sortMode;
    sortSelect.addEventListener("change", () => {
        sortMode = sortSelect.value;
        currentPage = 0;
        update();
    });

    const refreshButton = createButton("Rescan", () =>
        refresh(refreshButton)
    );
    const previousButton = createButton("← Previous", () => {
        currentPage--;
        renderPage();
    });
    const nextButton = createButton("Next →", () => {
        currentPage++;
        renderPage();
    });

    controls.append(unusedButton, usedButton, sortSelect, refreshButton);
    navigation.append(previousButton, pageLabel, nextButton);
    container.append(
        createElement("h2", "", isImage ? "Images" : "Documents"),
        status,
        controls,
        navigation,
        grid
    );
    dv.container.appendChild(container);

    function setFilter(unused) {
        showUnused = unused;
        currentPage = 0;
        unusedButton.classList.toggle("active", unused);
        usedButton.classList.toggle("active", !unused);
        update();
    }

    function createSourceList(file) {
        const sources = catalog.usedBy.get(normalize(file.path));
        if (!sources?.size) return null;

        const list = createElement("div", "media-gallery-links");

        for (const sourcePath of [...sources].sort()) {
            const link = createElement("a", "", sourcePath.split("/").pop());
            link.href = sourcePath;
            link.addEventListener("click", event => {
                event.preventDefault();
                openPath(sourcePath);
            });
            list.appendChild(link);
        }

        return list;
    }

    function createCard(file) {
        const card = createElement("div", "media-gallery-item");
        const link = createElement(
            "a",
            isImage ? "media-gallery-image-link" : "media-gallery-pdf-link"
        );

        link.href = file.path;
        link.addEventListener("click", event => {
            event.preventDefault();
            openPath(file.path);
        });

        if (isImage) {
            const image = createElement("img");
            image.loading = "lazy";
            image.decoding = "async";
            image.alt = file.name;
            showImage(image, file);
            link.appendChild(image);
        } else {
            link.appendChild(
                createElement("div", "media-gallery-pdf-icon", "PDF")
            );
        }

        card.append(link, createElement("div", "media-gallery-name", file.name));

        if (isImage) {
            card.appendChild(createElement(
                "div",
                "media-gallery-size",
                formatFileSize(file.stat.size)
            ));
        }

        const sourceList = createSourceList(file);
        if (sourceList) card.appendChild(sourceList);

        return card;
    }

    // Filter and sort only when something changes,
    // not on every page turn.
    function update() {
        visibleFiles = catalog.files
            .filter(file =>
                catalog.usedBy.has(normalize(file.path)) !== showUnused
            )
            .sort(SORT_OPTIONS[sortMode][1]);

        const usedCount = catalog.usedBy.size;
        const total = catalog.files.length;

        status.textContent =
            `${total - usedCount} unused ${noun} · ` +
            `${usedCount} used ${noun} · ${total} total`;

        renderPage();
    }

    function renderPage() {
        const totalPages = Math.max(
            1,
            Math.ceil(visibleFiles.length / PAGE_SIZE)
        );
        currentPage = Math.max(0, Math.min(currentPage, totalPages - 1));

        pageLabel.textContent = `Page ${currentPage + 1} of ${totalPages}`;
        previousButton.disabled = currentPage === 0;
        nextButton.disabled = currentPage >= totalPages - 1;

        const start = currentPage * PAGE_SIZE;
        const cards = visibleFiles
            .slice(start, start + PAGE_SIZE)
            .map(createCard);

        if (!cards.length) {
            cards.push(createElement(
                "p",
                "media-gallery-empty",
                `No ${showUnused ? "unused" : "used"} ${emptyNoun} found.`
            ));
        }

        grid.replaceChildren(...cards);
    }

    return { update };
}

// ==========================================
// INITIALISE
// ==========================================

const galleries = [];

async function refresh(button) {
    button.disabled = true;
    button.textContent = "Scanning...";

    try {
        await scanVault();
        for (const gallery of galleries) gallery.update();
    } catch (error) {
        console.error("Gallery scan failed:", error);
        new Notice("Scan failed. See the console.");
    } finally {
        button.disabled = false;
        button.textContent = "Rescan";
    }
}

dv.container.textContent =
    "Scanning images and PDF files...";

try {
    await scanVault();
    dv.container.textContent = "";

    for (const catalog of catalogs) {
        galleries.push(createGallery(catalog, refresh));
    }

    for (const gallery of galleries) gallery.update();
} catch (error) {
    console.error("Loading gallery failed:", error);
    dv.container.textContent = "Loading the gallery failed. See the console.";
}
```
