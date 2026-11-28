+++
title = "Freedom App — Музыкальные референсы"
date = 2026-11-28
layout = "page"
aliases = ["/freedom-refs", "/refs-freedom"]
+++

{{< rawhtml >}}
<style>
/* Скрываем стандартный заголовок темы и разделители */
.post > .post-title,
h1.post-title,
h2.post-title,
header .post-title,
.post-title,
.post hr,
.post-info {
    display: none !important;
}

.refs-container {
    max-width: 820px;
    margin: 0 auto;
    padding: 10px 0 48px;
}

.refs-header {
    margin-bottom: 1.75rem;
    padding-bottom: 1.5rem;
    border-bottom: 1px solid rgba(191, 205, 224, 0.15);
}

.refs-header h1 {
    font-size: 2.2rem;
    font-weight: 700;
    margin: 0 0 0.6rem 0;
    color: #fff;
    letter-spacing: -0.02em;
}

.refs-header .subtitle {
    font-size: 1.05rem;
    color: #8f9bb0;
    margin: 0;
    line-height: 1.5;
}

.download-all-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    flex-wrap: wrap;
    background: rgba(59, 51, 85, 0.28);
    border: 1px solid rgba(121, 112, 169, 0.4);
    border-radius: 12px;
    padding: 18px 22px;
    margin-bottom: 2.25rem;
}

.download-all-info {
    display: flex;
    flex-direction: column;
    gap: 4px;
}

.download-all-title {
    font-size: 1.02rem;
    font-weight: 600;
    color: #f0f4fc;
}

.download-all-desc {
    font-size: 0.88rem;
    color: #9ba7be;
}

.download-all-btn {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: #7970a9;
    color: #fff !important;
    text-decoration: none !important;
    font-size: 0.92rem;
    font-weight: 600;
    padding: 10px 18px;
    border-radius: 8px;
    transition: background 0.2s ease, transform 0.15s ease;
    white-space: nowrap;
}

.download-all-btn:hover {
    background: #8c83bd;
    transform: translateY(-1px);
}

.download-all-btn svg {
    width: 17px;
    height: 17px;
}

.ref-card {
    background: rgba(255, 255, 255, 0.025);
    border: 1px solid rgba(191, 205, 224, 0.12);
    border-radius: 12px;
    padding: 24px;
    margin-bottom: 2.25rem;
    transition: border-color 0.2s ease;
}

.ref-card:hover {
    border-color: rgba(191, 205, 224, 0.25);
}

.ref-meta {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 10px;
    flex-wrap: wrap;
}

.ref-meta-left {
    display: flex;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
}

.ref-badge {
    background: rgba(59, 51, 85, 0.7);
    color: #e1e8f5;
    border: 1px solid rgba(121, 112, 169, 0.4);
    padding: 3px 10px;
    border-radius: 6px;
    font-size: 0.78rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.05em;
}

.ref-tag {
    color: #7b889e;
    font-size: 0.85rem;
}

.ref-source-link {
    font-size: 0.82rem;
    color: #9ba7be !important;
    text-decoration: none;
    border-bottom: 1px dashed rgba(155, 167, 190, 0.4);
    transition: color 0.15s ease, border-color 0.15s ease;
}

.ref-source-link:hover {
    color: #fff !important;
    border-color: #fff;
}

.ref-title {
    font-size: 1.35rem;
    font-weight: 600;
    color: #f0f4fc;
    margin: 0 0 16px 0;
}

.ref-video-wrapper {
    position: relative;
    width: 100%;
    padding-top: 56.25%;
    background: #000;
    border-radius: 8px;
    overflow: hidden;
    margin: 16px 0 14px;
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.45);
}

.ref-video-wrapper video {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border: 0;
    outline: none;
}

.ref-video-portrait-wrapper {
    max-width: 400px;
    margin: 16px auto 14px;
    border-radius: 8px;
    overflow: hidden;
    background: #000;
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.45);
}

.ref-video-portrait-wrapper video {
    display: block;
    width: 100%;
    max-height: 540px;
    background: #000;
    outline: none;
}

.ref-downloads {
    display: flex;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
    margin: 0 0 18px 0;
}

.ref-dl-link {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    font-size: 0.82rem;
    font-weight: 500;
    color: #cbd5e6 !important;
    text-decoration: none !important;
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(191, 205, 224, 0.16);
    padding: 5px 11px;
    border-radius: 6px;
    transition: background 0.15s ease, border-color 0.15s ease;
}

.ref-dl-link:hover {
    background: rgba(121, 112, 169, 0.22);
    border-color: rgba(121, 112, 169, 0.55);
}

.ref-dl-link svg {
    width: 14px;
    height: 14px;
}

.ref-comment-block {
    background: rgba(0, 5, 5, 0.55);
    border-left: 3px solid #7970a9;
    border-radius: 0 8px 8px 0;
    padding: 16px 20px;
    margin-top: 12px;
}

.ref-comment-label {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 0.8rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: #9ba7be;
    margin-bottom: 8px;
}

.ref-comment-label svg {
    width: 15px;
    height: 15px;
    stroke: #7970a9;
}

.ref-comment-text {
    font-size: 0.98rem;
    line-height: 1.6;
    color: #dbe4f3;
    margin: 0;
}

.ref-comment-text + .ref-comment-text {
    margin-top: 10px;
}

.ref-comment-text strong {
    color: #f0f4fc;
}

.summary-card {
    background: rgba(59, 51, 85, 0.16);
    border: 1px solid rgba(121, 112, 169, 0.3);
    border-radius: 12px;
    padding: 22px 24px;
    margin-top: 1rem;
}

.summary-card h2 {
    font-size: 1.2rem;
    font-weight: 600;
    color: #f0f4fc;
    margin: 0 0 12px 0;
}

.summary-list {
    margin: 0;
    padding-left: 1.2rem;
    color: #dbe4f3;
    line-height: 1.65;
    font-size: 0.96rem;
}

.summary-list li + li {
    margin-top: 8px;
}

.summary-list strong {
    color: #fff;
}

@media (max-width: 640px) {
    .ref-card,
    .summary-card {
        padding: 16px;
    }
    .download-all-bar {
        padding: 16px;
    }
    .refs-header h1 {
        font-size: 1.7rem;
    }
}
</style>

<div class="refs-container">
    <div class="refs-header">
        <h1>Freedom App — Музыкальные референсы</h1>
        <p class="subtitle">Подборка референсов под минутный презентационный ролик в Париже: гибрид академической фактуры (рояль, камерный оркестр) и современной электроники с контрастом стаккато и легато.</p>
    </div>

    <!-- Общая ссылка на скачивание всех референсов -->
    <div class="download-all-bar">
        <div class="download-all-info">
            <span class="download-all-title">Скачать все референсы одним архивом</span>
            <span class="download-all-desc">3 видео (MP4) + 3 отдельные аудиодорожки (MP3 320 kbps) под бордоматик · ~40 МБ</span>
        </div>
        <a class="download-all-btn" href="/videos/freedom/freedom-refs.zip" download="freedom-refs.zip">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
            <span>Скачать все (.zip)</span>
        </a>
    </div>

    <!-- Референс 1 -->
    <div class="ref-card">
        <div class="ref-meta">
            <div class="ref-meta-left">
                <span class="ref-badge">Референс 1</span>
                <span class="ref-tag">Piano • Cinematic • 1:03</span>
            </div>
            <a class="ref-source-link" href="https://www.youtube.com/watch?v=MvJ7PsQ1yyQ" target="_blank" rel="noopener">Оригинал на YouTube ↗</a>
        </div>
        <h2 class="ref-title">Moncler Karakoram — Фортепиано и форма кульминации</h2>

        <div class="ref-video-wrapper">
            <video controls playsinline preload="metadata">
                <source src="/videos/freedom/01-moncler-karakoram.mp4" type="video/mp4">
                Ваш браузер не поддерживает воспроизведение видео.
            </video>
        </div>

        <div class="ref-downloads">
            <a class="ref-dl-link" href="/videos/freedom/01-moncler-karakoram.mp4" download="01-moncler-karakoram.mp4">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
                <span>Видео MP4 (9 МБ)</span>
            </a>
            <a class="ref-dl-link" href="/videos/freedom/audio/01-moncler-karakoram.mp3" download="01-moncler-karakoram.mp3">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/></svg>
                <span>Аудио MP3 (2.4 МБ)</span>
            </a>
        </div>

        <div class="ref-comment-block">
            <div class="ref-comment-label">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path></svg>
                <span>Описание и как подходит нам</span>
            </div>
            <p class="ref-comment-text">
                <strong>О рефе:</strong> Zelig Sound для Moncler. Строгая остинатная партия фортепиано держит пульс на протяжении всей минуты, постепенно обрастая низкими струнными, пэдами и приглушённым саунд-дизайном, с точной кульминацией на логотипе и чистым резким уходом в тишину.
            </p>
            <p class="ref-comment-text">
                <strong>Как ложится к нам:</strong> даёт опорный характер фортепиано (под живой рояль на сцене и французский контекст) без банальности вроде Сати. Показывает, как удержать зрителя в состоянии и довести композицию до уверенного финала на появлении Эйфелевой башни и логотипа <em>Freedom / Liberté</em>.
            </p>
        </div>
    </div>

    <!-- Референс 2 -->
    <div class="ref-card">
        <div class="ref-meta">
            <div class="ref-meta-left">
                <span class="ref-badge">Референс 2</span>
                <span class="ref-tag">Electronic • Tactile • 1:00</span>
            </div>
            <a class="ref-source-link" href="https://vimeo.com/759914193" target="_blank" rel="noopener">Оригинал на Vimeo ↗</a>
        </div>
        <h2 class="ref-title">Google Design — Электронная пульсация и тактильность</h2>

        <div class="ref-video-wrapper">
            <video controls playsinline preload="metadata">
                <source src="/videos/freedom/02-google-design-material-explorations.mp4" type="video/mp4">
                Ваш браузер не поддерживает воспроизведение видео.
            </video>
        </div>

        <div class="ref-downloads">
            <a class="ref-dl-link" href="/videos/freedom/02-google-design-material-explorations.mp4" download="02-google-design-material-explorations.mp4">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
                <span>Видео MP4 (12 МБ)</span>
            </a>
            <a class="ref-dl-link" href="/videos/freedom/audio/02-google-design-material-explorations.mp3" download="02-google-design-material-explorations.mp3">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/></svg>
                <span>Аудио MP3 (2.3 МБ)</span>
            </a>
        </div>

        <div class="ref-comment-block">
            <div class="ref-comment-label">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path></svg>
                <span>Описание и как подходит нам</span>
            </div>
            <p class="ref-comment-text">
                <strong>О рефе:</strong> Zelig Sound для Google Design. Электронный арпеджированный синт с плавным раскрытием фильтра, наслаиванием перкуссии и тактильного саунд-дизайна под морфинг абстрактных форм, а на 0:48 — резкий сброс динамики в чистую разреженную концовку.
            </p>
            <p class="ref-comment-text">
                <strong>Как ложится к нам:</strong> закрывает электронную сторону гибрида — расслоение голосовой волны на клавиши, ускорение при сборке нот в сферу ИИ-ассистента и резкий контраст разгона с притормаживанием (на моменте подписи и финального сигнала от башни).
            </p>
        </div>
    </div>

    <!-- Референс 3 -->
    <div class="ref-card">
        <div class="ref-meta">
            <div class="ref-meta-left">
                <span class="ref-badge">Референс 3</span>
                <span class="ref-tag">Chamber Orchestra • Legato / Staccato • 0:41</span>
            </div>
            <span class="ref-tag">Volvo Cars (локальный реф)</span>
        </div>
        <h2 class="ref-title">Volvo XC60 — Камерный оркестр: переключение легато и стаккато</h2>

        <div class="ref-video-portrait-wrapper">
            <video controls playsinline preload="metadata">
                <source src="/videos/freedom/03-volvo-xc60.mp4" type="video/mp4">
                Ваш браузер не поддерживает воспроизведение видео.
            </video>
        </div>

        <div class="ref-downloads">
            <a class="ref-dl-link" href="/videos/freedom/03-volvo-xc60.mp4" download="03-volvo-xc60.mp4">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
                <span>Видео MP4 (14 МБ)</span>
            </a>
            <a class="ref-dl-link" href="/videos/freedom/audio/03-volvo-xc60.mp3" download="03-volvo-xc60.mp3">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/></svg>
                <span>Аудио MP3 (1.6 МБ)</span>
            </a>
        </div>

        <div class="ref-comment-block">
            <div class="ref-comment-label">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path></svg>
                <span>Описание и как подходит нам</span>
            </div>
            <p class="ref-comment-text">
                <strong>О рефе:</strong> камерно-оркестровый саундтрек к презентации Volvo XC60. Старт с мягкого протяжного легато (струнные и деревянные духовые на появлении тонкой световой линии в темноте), с 0:14 переключение в более собранный ритмичный стаккато-рисунок, и возврат к широкому легато на финальном пэкшоте.
            </p>
            <p class="ref-comment-text">
                <strong>Как ложится к нам:</strong> точный пример того, как натурально объединить протяжность (легато) и графичный ритм (стаккато) без резкого «слома». Хорошо ложится на контраст наших сцен: мягкие линии партитур, подпись и преломления внутри сферы против более жёсткой геометрии связей и сетки Эйфелевой башни.
            </p>
        </div>
    </div>

    <!-- Сводная карта -->
    <div class="summary-card">
        <h2>Как элементы рефов собираются в нашу драматургию (~1 мин)</h2>
        <ul class="summary-list">
            <li><strong>Старт (голос → градиентная волна):</strong> тихий вход с протяжным легато и тонкой текстурой в духе <em>Volvo</em> + <em>Moncler</em>.</li>
            <li><strong>Разгон 1 (расслоение на клавиши → ноты и связи):</strong> подключаем фортепианную пульсацию (<em>Moncler</em>), стаккато-акценты (<em>Volvo</em>) и электронный ритм (<em>Google Design</em>).</li>
            <li><strong>Притормаживание и сборка (графические партитуры → подпись → сфера помощника):</strong> мягкое легато и воздух на подписи и преломлениях внутри сферы, резкий электронно-тактильный импульс на трансформации.</li>
            <li><strong>Отлёт и финал (сеть связей → Эйфелева башня → сигнал → Freedom / Liberté):</strong> совмещение оркестрового объёма с жёсткой геометрией ритма, чёткий финальный сигнал-акцент и чистый выход.</li>
        </ul>
    </div>
</div>
{{< /rawhtml >}}
