
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Concept Lab — V.03</title>

<style>
*{box-sizing:border-box}
body{margin:0;background:#f4f2ec;color:#293c32;font:15px/1.6 Arial,sans-serif}
header{padding:20px 5%;border-bottom:1px solid #ccd2c8;display:flex;justify-content:space-between;letter-spacing:2px}
main{max-width:1250px;margin:auto;padding:32px 24px}
h1,h2,h3{font-family:Georgia,serif;font-weight:400;line-height:1.15}
h1{font-size:clamp(38px,6vw,68px);margin:20px 0}
h2{font-size:30px}
h3{font-size:26px}
small{letter-spacing:1.5px;text-transform:uppercase;color:#66776b}
section{margin:30px 0;padding:24px;background:white;border:1px solid #d5d9d0}
label{display:block;font-weight:bold;margin:12px 0 5px}
input,textarea,select{width:100%;padding:12px;border:1px solid #b9c4b9;background:#fafaf7;font:inherit;color:inherit}
textarea{min-height:90px;resize:vertical}
button{font:inherit;padding:10px 16px;background:#344b40;color:white;border:1px solid #344b40;cursor:pointer;margin:8px 6px 0 0}
button.secondary{background:white;color:#344b40}
button:disabled{opacity:.5;cursor:default}
button:focus-visible,input:focus-visible,textarea:focus-visible{outline:3px solid #b49c6d;outline-offset:2px}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:18px}
.card{border:1px solid #d5d9d0;padding:18px;background:#fff;overflow-wrap:anywhere}
.visual{background:#e9e8df;margin:-18px -18px 18px}
.visual svg{display:block;width:100%;height:auto}
.note{background:#e9eee6;padding:14px}
.muted{color:#66776b;font-size:13px}
.relation{display:block;border-bottom:1px solid #ddd;padding:12px 0;font-weight:normal}
.relation input{width:auto;margin-right:10px}
.refs{display:flex;gap:10px;flex-wrap:wrap}
.refs img{width:120px;height:90px;object-fit:contain;background:#eee}
.refs figure{margin:8px 0;max-width:120px;overflow-wrap:anywhere}
a{color:#344b40}
footer{font-size:12px;color:#66776b}
[hidden]{display:none!important}

@media(max-width:700px){
    .grid{grid-template-columns:1fr}
    section{padding:16px}
}
</style>
</head>

<body>

<header>
    <strong>CONCEPT / LAB</strong>
    <span>V.03 — RESEARCH TO CONCEPT</span>
</header>

<main>

<small>Spatial design research tool</small>

<h1>Find the idea behind the space.</h1>

<p>
    Explore meaningful connections between research,
    conceptual inspiration and spatial experimentation.
    Develop your own concept, not a generated design solution.
</p>

<!-- STAGE 1: UNDERSTAND -->

<section>

    <small>01 / Understand</small>
    <h2>Project context</h2>

    <div class="grid">

        <div>

            <label for="project">Project title</label>
            <input id="project">

            <label for="brief">Brief and design intent</label>
            <textarea id="brief"></textarea>

            <label for="site">Site and context</label>
            <textarea id="site"></textarea>

        </div>

        <div>

            <label for="users">Users and their needs</label>
            <textarea id="users"></textarea>

            <label for="research">
                Key research findings (one finding per line)
            </label>
            <textarea id="research"></textarea>

            <label for="images">
                Mood boards, sketches and visual research
            </label>

            <input type="file" id="images"
                accept="image/*" multiple>

            <div class="refs" id="refs"></div>

            <p class="muted">
                Images remain local references;
                their content is not analysed.
            </p>

        </div>

    </div>

    <button id="analyse">
        Identify relationships →
    </button>

    <button class="secondary" id="example">
        Load youth centre example
    </button>

    <p id="status" role="status"></p>

</section>

<!-- STAGE 2: CONNECT -->

<section id="connect" hidden>

    <small>02 / Connect</small>

    <h2>What matters in your research?</h2>

    <p>
        These are suggested readings of your research,
        not verified conclusions.
        Select only those you agree with.
    </p>

    <div id="relations"></div>

    <label for="custom">
        Add your own relationship or tension
    </label>

    <input id="custom"
        placeholder="e.g. Privacy alongside social participation">

    <button class="secondary" id="add">
        Add relationship
    </button>

    <button id="explore">
        Explore conceptual directions →
    </button>

</section>

<!-- STAGE 3: EXPLORE -->

<section id="exploration" hidden>

    <small>03 / Explore</small>

    <h2>Conceptual starting points</h2>

    <p>
        Each direction connects a selected research
        relationship to an analogy and a spatial experiment.
    </p>

    <label for="lens">Conceptual approach</label>

    <select id="lens">

        <option value="all">All approaches</option>
        <option>Metaphorical</option>
        <option>Experiential</option>
        <option>Spatial / functional</option>
        <option>Contextual</option>
        <option>Process-driven</option>

    </select>

    <button id="more" class="secondary">
        Explore alternative directions
    </button>

    <div id="board" class="grid"></div>

</section>

<!-- STAGE 4: DEVELOP -->

<section>

    <small>04 / Develop</small>

    <h2>Your selected inspiration</h2>

    <div id="saved" class="grid"></div>

    <label for="reflection">
        Your own concept and next steps
    </label>

    <textarea id="reflection"
        placeholder="What is the underlying idea? How could it guide spatial decisions? What will you test?"></textarea>

    <button id="export">
        Export research and inspiration board
    </button>

</section>

<footer>
    V.03 · Curated concept library, keyword matching
    and SVG diagrams. No AI, no image analysis,
    no external data processing.
    Save your work before closing this page.
</footer>

</main>

<script>

const $ = id => document.getElementById(id);

// ARCHITECTURAL CONCEPT LIBRARY

const library = [

    {
        title: 'Interweaving',

        lens: 'Metaphorical',

        tags: [
            'connection', 'identity', 'exchange',
            'community', 'belonging'
        ],

        analogy:
            'Woven fibres retain their identity while forming a collective structure.',

        why:
            'Explore how independent groups or activities can support one another without becoming identical.',

        spatial:
            'Intersecting journeys, overlapping programmes and shared resources.',

        experiment:
            'Use two different paper strips to represent different users or activities. Test three ways of interweaving them, then annotate where interaction occurs.',

        visual: 'weave',

        search: 'woven fibres interlacing textile structure'
    },

    {
        title: 'Archipelago',

        lens: 'Contextual',

        tags: [
            'isolation', 'connection', 'rural',
            'urban', 'independence', 'community'
        ],

        analogy:
            'An archipelago contains distinct islands linked through routes and shared systems.',

        why:
            'Explore how separation and connection can coexist.',

        spatial:
            'Independent clusters, connecting routes and shared destinations.',

        experiment:
            'Arrange five separate card forms. Test direct, indirect and shared connections. Compare accessibility and autonomy.',

        visual: 'network',

        search: 'archipelago aerial islands causeways'
    },

    {
        title: 'Graduated thresholds',

        lens: 'Spatial / functional',

        tags: [
            'privacy', 'independence', 'belonging',
            'safety', 'connection', 'sensory'
        ],

        analogy:
            'Layers of a shell or translucent screens create degrees of protection.',

        why:
            'Explore a spectrum between individual retreat and collective participation.',

        spatial:
            'Public to private gradients, optional social contact and transitional spaces.',

        experiment:
            'Create a section or layered tracing-paper model showing four degrees of enclosure. Trace a user journey through each.',

        visual: 'layers',

        search: 'translucent layered screens architectural thresholds'
    },

    {
        title: 'Expanding horizons',

        lens: 'Experiential',

        tags: [
            'learning', 'opportunity', 'confidence',
            'independence', 'accessibility', 'growth'
        ],

        analogy:
            'A narrowing path opening onto a wider landscape changes the sense of possibility.',

        why:
            'Explore how gradual discovery might support confidence and choice.',

        spatial:
            'Progressive disclosure, framed views and expanding opportunities for participation.',

        experiment:
            'Sketch five sequential perspectives from familiar to unfamiliar space. Compare how light, scale and visibility affect the experience.',

        visual: 'sequence',

        search: 'narrow passage opening expansive landscape architecture'
    },

    {
        title: 'Confluence',

        lens: 'Spatial / functional',

        tags: [
            'movement', 'connection', 'exchange',
            'circulation', 'community'
        ],

        analogy:
            'Separate tributaries converge into a shared river.',

        why:
            'Explore how independent journeys might create opportunities for encounters.',

        spatial:
            'Circulation intersections, shared destinations and alternative routes.',

        experiment:
            'Draw three user journeys independently, overlay them, then test where encounters are optional rather than forced.',

        visual: 'flow',

        search: 'river tributaries confluence aerial'
    },

    {
        title: 'Adaptive framework',

        lens: 'Process-driven',

        tags: [
            'adaptability', 'growth', 'change',
            'learning', 'independence'
        ],

        analogy:
            'A trellis provides support while allowing growth in different directions.',

        why:
            'Explore how a stable framework can accommodate changing needs.',

        spatial:
            'Fixed services with flexible occupation, modular boundaries and adaptable activity zones.',

        experiment:
            'Make a fixed grid and movable inserts. Test three different occupancy scenarios without changing the framework.',

        visual: 'grid',

        search: 'trellis plant growth modular framework'
    },

    {
        title: 'Shelter and prospect',

        lens: 'Experiential',

        tags: [
            'safety', 'privacy', 'wellbeing',
            'sensory', 'accessibility'
        ],

        analogy:
            'A sheltered edge offers protection while maintaining a view outward.',

        why:
            'Explore the relationship between feeling secure and remaining aware of surrounding activity.',

        spatial:
            'Retreat spaces, sightlines, seating orientation and controlled sensory exposure.',

        experiment:
            'Sketch three sections with different degrees of enclosure and visibility. Compare comfort for contrasting users.',

        visual: 'shelter',

        search: 'sheltered alcove framed landscape view'
    },

    {
        title: 'Palimpsest',

        lens: 'Contextual',

        tags: [
            'history', 'heritage', 'identity',
            'change', 'site', 'culture'
        ],

        analogy:
            'A palimpsest retains traces of earlier layers beneath new additions.',

        why:
            'Explore how existing identity might remain legible through transformation.',

        spatial:
            'Retained fabric, visible traces, contrasting interventions and historical routes.',

        experiment:
            'Overlay a site drawing with existing traces and proposed interventions. Test what to reveal, retain or reinterpret.',

        visual: 'layers',

        search: 'palimpsest architectural adaptive reuse material traces'
    },

    {
        title: 'Permeable boundaries',

        lens: 'Metaphorical',

        tags: [
            'accessibility', 'connection', 'privacy',
            'sensory', 'safety'
        ],

        analogy:
            'A membrane selectively allows exchange across a boundary.',

        why:
            'Explore how a boundary can connect as well as separate.',

        spatial:
            'Visual permeability, acoustic separation, controlled access and degrees of openness.',

        experiment:
            'Create three boundary models using perforated card, mesh and translucent paper. Compare what each allows through and what it restricts.',

        visual: 'membrane',

        search: 'permeable membranes perforated architectural screens'
    },

    {
        title: 'Rhythm of occupation',

        lens: 'Process-driven',

        tags: [
            'movement', 'adaptability', 'change',
            'circulation', 'community'
        ],

        analogy:
            'Musical rhythms contain repeated patterns, pauses and variations.',

        why:
            'Explore how patterns of activity and inactivity could influence spatial organisation.',

        spatial:
            'Alternating active and quiet zones, spatial sequences and changing patterns of occupation.',

        experiment:
            'Map activity over time, then translate the pattern into a sequence of solids and voids.',

        visual: 'rhythm',

        search: 'musical rhythm graphic notation spatial sequence'
    }

];

// RESEARCH RELATIONSHIP RULES

const rules = [

    [
        'Connection and independence',
        [
            'connection', 'independence',
            'privacy', 'belonging', 'community'
        ],
        /connect|community|belong|social|exchange/i,
        /independen|privacy|autonomy|choice/i
    ],

    [
        'Separation and connection',
        [
            'isolation', 'connection',
            'rural', 'urban', 'exchange'
        ],
        /isolat|remote|rural|separat/i,
        /connect|community|urban|exchange/i
    ],

    [
        'Security and participation',
        [
            'safety', 'privacy',
            'wellbeing', 'connection'
        ],
        /safe|secure|protect|anxiety/i,
        /social|participat|community|connect/i
    ],

    [
        'Access and opportunity',
        [
            'accessibility', 'learning',
            'opportunity', 'growth'
        ],
        /access|barrier|inequal/i,
        /learn|opportunit|skill|education/i
    ],

    [
        'Continuity and transformation',
        [
            'history', 'heritage',
            'identity', 'change', 'site'
        ],
        /histor|heritage|existing|culture/i,
        /chang|adapt|new|transform/i
    ],

    [
        'Movement and encounter',
        [
            'movement', 'circulation',
            'connection', 'exchange'
        ],
        /movement|circulation|route|journey|flow/i,
        /social|connect|encounter|exchange/i
    ],

    [
        'Stability and adaptability',
        [
            'adaptability', 'growth',
            'change', 'independence'
        ],
        /flexib|adapt|chang|growth/i,
        /need|user|activity|support/i
    ],

    [
        'Sensory comfort and engagement',
        [
            'sensory', 'wellbeing',
            'privacy', 'safety'
        ],
        /sensory|noise|light|acoustic|stress/i,
        /comfort|wellbeing|engag|privacy|safe/i
    ]

];

let relationships = [];
let chosen = [];
let saved = [];
let batch = 0;
let images = [];

const fields = [
    'project',
    'brief',
    'site',
    'users',
    'research'
];

// EXTRACT RESEARCH EVIDENCE

function evidence() {

    return fields.slice(1).flatMap(k =>
        $(k).value
            .split(/\n+|(?<=[.!?])\s+/)
            .map(t => t.trim())
            .filter(Boolean)
            .map(t => ({
                field: k,
                text: t
            }))
    );
}

function el(tag, text, cls) {

    const n = document.createElement(tag);

    if (text !== undefined) {
        n.textContent = text;
    }

    if (cls) {
        n.className = cls;
    }

    return n;
}

// DISPLAY RESEARCH RELATIONSHIPS

function renderRelations() {

    const box = $('relations');

    box.replaceChildren();

    relationships.forEach((r, i) => {

        const label = el(
            'label',
            undefined,
            'relation'
        );

        const check = el('input');

        check.type = 'checkbox';
        check.value = i;
        check.checked = r.selected !== false;

        check.onchange = () => {
            r.selected = check.checked;
        };

        label.append(
            check,
            el('strong', r.title)
        );

        r.evidence.forEach(e => {

            label.append(
                el(
                    'p',
                    e.field + ': ' + e.text,
                    'muted'
                )
            );

        });

        box.append(label);

    });
}

// IDENTIFY RELATIONSHIPS

$('analyse').onclick = () => {

    const ev = evidence();

    if (!ev.length) {

        $('status').textContent =
            'Add some project research first.';

        return;
    }

    relationships = rules

        .filter(r =>
            ev.some(e => r[2].test(e.text)) &&
            ev.some(e => r[3].test(e.text))
        )

        .map(r => ({

            title: r[0],

            tags: r[1],

            evidence: ev.filter(e =>
                r[2].test(e.text) ||
                r[3].test(e.text)
            ).slice(0, 4)

        }));

    $('status').textContent = relationships.length

        ? 'Review the suggested relationships below.'

        : 'No reliable predefined relationship found. Add your own interpretation below.';

    $('connect').hidden = false;

    $('exploration').hidden = true;

    renderRelations();

    $('connect').scrollIntoView({
        behavior: 'smooth'
    });
};

// CUSTOM RELATIONSHIPS

$('add').onclick = () => {

    const t = $('custom').value.trim();

    if (!t) return;

    const tags = [
        ...new Set(library.flatMap(c => c.tags))
    ].filter(k =>
        t.toLowerCase().includes(k)
    );

    relationships.push({

        title: t,

        tags,

        evidence: [{
            field: 'Designer interpretation',
            text: t
        }]

    });

    $('custom').value = '';

    renderRelations();
};

// IMAGE UPLOADS

$('images').onchange = async e => {

    const files = Array.from(
        e.target.files
    ).slice(0, 8 - images.length);

    for (const f of files) {

        if (
            !/^image\/(png|jpeg|webp|gif)$/.test(f.type)
            || f.size > 10000000
        ) {
            continue;
        }

        const data = await new Promise(
            (resolve, reject) => {

                const r = new FileReader();

                r.onload = () => resolve(r.result);

                r.onerror = reject;

                r.readAsDataURL(f);

            }
        ).catch(() => null);

        if (data) {

            images.push({
                name: f.name,
                data
            });

        }
    }

    e.target.value = '';

    renderRefs();
};

function renderRefs() {

    $('refs').replaceChildren();

    images.forEach((im, i) => {

        const f = el('figure');

        const img = el('img');

        img.src = im.data;
        img.alt = im.name;

        const b = el(
            'button',
            'Remove',
            'secondary'
        );

        b.onclick = () => {

            images.splice(i, 1);

            renderRefs();

        };

        f.append(
            img,
            el('figcaption', im.name, 'muted'),
            b
        );

        $('refs').append(f);

    });
}

// CONCEPTUAL VISUAL DIAGRAMS

function diagram(type) {

    const bg = '#e9e8df';
    const dark = '#344b40';
    const mid = '#84998a';
    const light = '#b8a383';

    let s = '';

    const rect = (x, y, w, h, c) =>
        `<rect x="${x}" y="${y}"
        width="${w}" height="${h}"
        fill="${c}"/>`;

    const circle = (x, y, r, c) =>
        `<circle cx="${x}" cy="${y}"
        r="${r}" fill="${c}"/>`;

    const path = (d, c, w = 3) =>
        `<path d="${d}" fill="none"
        stroke="${c}" stroke-width="${w}"/>`;

    // INTERWEAVING

    if (type === 'weave') {

        for (let i = 0; i < 5; i++) {

            s += path(
                `M${45+i*65} 20
                Q${100+i*65} 130
                ${45+i*65} 280`,
                dark,
                17
            );

            s += path(
                `M20 ${40+i*50}
                Q200 ${95+i*35}
                380 ${40+i*50}`,
                light,
                13
            );

        }

    // ARCHIPELAGO

    } else if (type === 'network') {

        s += path(
            'M65 75 L190 150 L330 65 M190 150 L315 245 M190 150 L75 235',
            dark,
            4
        );

        [
            [65,75],
            [190,150],
            [330,65],
            [315,245],
            [75,235]
        ].forEach((p, i) => {

            s += circle(
                ...p,
                i === 1 ? 36 : 25,
                i === 1 ? dark : mid
            );

        });

    // GRADUATED THRESHOLDS

    } else if (type === 'layers') {

        [0,1,2,3].forEach(i => {

            s += rect(
                25+i*40,
                20+i*30,
                350-i*80,
                260-i*60,
                [light,mid,'#627e6a',dark][i]
            );

        });

    // EXPANDING HORIZONS

    } else if (type === 'sequence') {

        for (let i = 0; i < 5; i++) {

            const h = 35+i*40;

            s += rect(
                22+i*74,
                150-h/2,
                55,
                h,
                i%2 ? mid : dark
            );

        }

        s += path(
            'M20 150 H380',
            light,
            3
        );

    // CONFLUENCE

    } else if (type === 'flow') {

        [
            'M15 30 Q120 30 200 150 T385 150',
            'M15 150 H385',
            'M15 270 Q120 270 200 150 T385 150'
        ].forEach((d, i) => {

            s += path(
                d,
                [mid,dark,light][i],
                12
            );

        });

    // ADAPTIVE FRAMEWORK

    } else if (type === 'grid') {

        for (let x = 40; x <= 360; x += 64) {

            for (let y = 40; y <= 260; y += 55) {

                s += `<rect x="${x}" y="${y}"
                    width="50" height="42"
                    fill="${(x+y)%3===0 ? mid : 'none'}"
                    stroke="${dark}"/>`;

            }
        }

    // SHELTER AND PROSPECT

    } else if (type === 'shelter') {

        s += path(
            'M65 245 V65 H235 V245',
            dark,
            18
        );

        s += circle(
            150,190,20,light
        );

        s += path(
            'M170 190 L365 85 M170 190 L365 245',
            mid,
            3
        );

    // PERMEABLE BOUNDARIES

    } else if (type === 'membrane') {

        for (let i = 0; i < 9; i++) {

            s += rect(
                185,
                15+i*32,
                30,
                i%2 ? 14 : 24,
                dark
            );

        }

        s += path(
            'M25 100 H375 M25 195 H375',
            mid,
            3
        );

    // RHYTHM OF OCCUPATION

    } else {

        for (let i = 0; i < 9; i++) {

            s += rect(
                20+i*42,
                70+(i%3)*25,
                18+(i%2)*12,
                160-(i%3)*50,
                i%2 ? mid : dark
            );

        }
    }

    return `
        <svg xmlns="http://www.w3.org/2000/svg"
            viewBox="0 0 400 300"
            role="img"
            aria-label="Conceptual ${type} diagram">

            <rect width="400" height="300"
                fill="${bg}"/>

            ${s}

        </svg>
    `;
}

// MATCH CONCEPTS TO RESEARCH

function candidates() {

    let out = [];

    for (const r of chosen) {

        for (const c of library) {

            if (
                $('lens').value !== 'all' &&
                c.lens !== $('lens').value
            ) {
                continue;
            }

            const matches = c.tags.filter(
                t => r.tags.includes(t)
            );

            out.push({

                c,

                r,

                matches,

                score: matches.length

            });

        }
    }

    return out.sort(
        (a,b) => b.score-a.score
    );
}

// CREATE CONCEPT CARDS

function card(item, isSaved = false) {

    const {c, r, matches} = item;

    const a = el(
        'article',
        undefined,
        'card'
    );

    const v = el(
        'div',
        undefined,
        'visual'
    );

    v.innerHTML = diagram(c.visual);

    a.append(

        v,

        el('small', c.lens),

        el('h3', c.title),

        el(
            'p',
            'Research relationship: ' + r.title
        ),

        el(
            'p',
            matches.length
                ? 'Matched themes: ' + matches.join(', ')
                : 'Open association — not a research match.',
            'muted'
        ),

        el('p', c.analogy),

        el('strong', 'Why explore this?'),

        el('p', c.why),

        el('strong', 'Possible spatial translation'),

        el('p', c.spatial),

        el(
            'p',
            'Experiment: ' + c.experiment,
            'note'
        )

    );

    const link = el(
        'a',
        'Find visual references ↗'
    );

    link.href =
        'https://www.google.com/search?tbm=isch&q='
        + encodeURIComponent(c.search);

    link.target = '_blank';

    link.rel = 'noopener noreferrer';

    a.append(
        link,
        el('br')
    );

    const b = el(
        'button',
        isSaved ? 'Remove' : 'Save direction',
        'secondary'
    );

    b.onclick = () => {

        if (isSaved) {

            saved = saved.filter(
                x => x !== item
            );

        } else if (

            !saved.some(x =>
                x.c.title === c.title &&
                x.r.title === r.title
            )

        ) {

            saved.push(item);

        }

        renderSaved();

    };

    a.append(b);

    return a;
}

// SAVED CONCEPTUAL DIRECTIONS

function renderSaved() {

    $('saved').replaceChildren(
        ...saved.map(x => card(x, true))
    );

    if (!saved.length) {

        $('saved').append(

            el(
                'p',
                'Save directions that you want to develop.',
                'muted'
            )

        );

    }
}

// GENERATE CONCEPTUAL DIRECTIONS

function generate() {

    const all = candidates();

    const relevant = all.filter(
        x => x.score > 0
    );

    const pool = relevant.length
        ? relevant
        : all;

    const unique = pool.filter(

        (x, i) => pool.findIndex(
            y => y.c.title === x.c.title
        ) === i

    );

    const start =
        batch * 3 % Math.max(1, unique.length);

    const items = unique.slice(
        start,
        start + 3
    );

    $('board').replaceChildren(
        ...items.map(x => card(x))
    );

    if (!items.length) {

        $('board').append(

            el(
                'p',
                'No directions available for this approach.'
            )

        );

    }

    if (!relevant.length) {

        $('board').prepend(

            el(
                'p',
                'No matched library entries for this selection. These are open associations, not research-derived recommendations.',
                'note'
            )

        );

    }
}

$('explore').onclick = () => {

    chosen = relationships.filter(
        r => r.selected !== false
    );

    if (!chosen.length) {

        alert(
            'Select or add a relationship first.'
        );

        return;
    }

    batch = 0;

    $('exploration').hidden = false;

    generate();

    $('exploration').scrollIntoView({
        behavior: 'smooth'
    });

};

$('more').onclick = () => {

    batch++;

    generate();

};

$('lens').onchange = () => {

    batch = 0;

    generate();

};

fields.forEach(k => {

    $(k).addEventListener('input', () => {

        $('connect').hidden = true;

        $('exploration').hidden = true;

    });

});

// EXAMPLE PROJECT

$('example').onclick = () => {

    $('project').value =
        'Connected youth centres';

    $('brief').value =
        'Explore exchange and opportunities between contrasting communities.';

    $('site').value =
        'Rural Uist and urban Glasgow.';

    $('users').value =
        'Young people need independence, safety and community belonging.';

    $('research').value =
        'Rural isolation can coexist with strong community connection.\n'
        + 'Urban proximity does not guarantee social connection.\n'
        + 'Barriers to access affect learning opportunities.';

    $('analyse').click();

};

// EXPORT RESEARCH AND INSPIRATION BOARD

$('export').onclick = () => {

    const doc =
        document.implementation.createHTMLDocument(
            'Concept Lab — V.03'
        );

    const style = doc.createElement('style');

    style.textContent = `

        body {
            font:16px/1.6 Arial;
            max-width:900px;
            margin:40px auto;
            padding:20px;
            color:#344b40;
        }

        svg {
            max-width:420px;
            width:100%;
        }

        article {
            border-top:1px solid #ccc;
            padding:20px 0;
            break-inside:avoid;
        }

        img {
            max-width:220px;
        }

        p {
            white-space:pre-wrap;
        }

    `;

    doc.head.append(style);

    doc.body.append(

        el(
            'h1',
            $('project').value || 'Untitled project'
        )

    );

    fields.slice(1).forEach(k => {

        doc.body.append(

            el('h2', k),

            el('p', $(k).value)

        );

    });

    images.forEach(im => {

        const img = el('img');

        img.src = im.data;

        img.alt = im.name;

        doc.body.append(img);

    });

    saved.forEach(item => {

        const a = card(item, true);

        a.querySelectorAll('button').forEach(
            b => b.remove()
        );

        item.r.evidence.forEach(e => {

            a.append(

                el(
                    'p',
                    'Source: ' + e.text
                )

            );

        });

        doc.body.append(a);

    });

    doc.body.append(

        el(
            'h2',
            'Designer interpretation'
        ),

        el(
            'p',
            $('reflection').value
        ),

        el(
            'p',
            'Rule-based prototype; suggestions require designer verification.'
        )

    );

    const url = URL.createObjectURL(

        new Blob(

            [
                '<!DOCTYPE html>'
                + doc.documentElement.outerHTML
            ],

            {type: 'text/html'}

        )

    );

    const a = el('a');

    a.href = url;

    a.download =
        'concept-lab-v03-board.html';

    a.click();

    setTimeout(
        () => URL.revokeObjectURL(url),
        1000
    );

};

renderSaved();

</script>

</body>
</html>
