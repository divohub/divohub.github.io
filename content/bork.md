+++
title = "Bork — Музыкальные референсы"
date = 2026-10-21
layout = "page"
aliases = ["/bork-refs", "/refs-bork"]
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

.bork-container {
    max-width: 800px;
    margin: 0 auto;
    padding: 10px 0 40px;
}

.bork-header {
    margin-bottom: 2.5rem;
    padding-bottom: 1.5rem;
    border-bottom: 1px solid rgba(191, 205, 224, 0.15);
}

.bork-header h1 {
    font-size: 2.2rem;
    font-weight: 700;
    margin: 0 0 0.6rem 0;
    color: #fff;
    letter-spacing: -0.02em;
}

.bork-header .subtitle {
    font-size: 1.05rem;
    color: #8f9bb0;
    margin: 0;
    line-height: 1.5;
}

.bork-ref-card {
    background: rgba(255, 255, 255, 0.025);
    border: 1px solid rgba(191, 205, 224, 0.12);
    border-radius: 12px;
    padding: 24px;
    margin-bottom: 2.5rem;
    transition: border-color 0.2s ease, transform 0.2s ease;
}

.bork-ref-card:hover {
    border-color: rgba(191, 205, 224, 0.25);
}

.ref-meta {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 10px;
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

.ref-title {
    font-size: 1.35rem;
    font-weight: 600;
    color: #f0f4fc;
    margin: 0 0 16px 0;
}

.ref-video-wrapper {
    position: relative;
    width: 100%;
    padding-top: 56.25%; /* 16:9 Aspect Ratio */
    background: #000;
    border-radius: 8px;
    overflow: hidden;
    margin: 16px 0 20px;
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.45);
}

.ref-video-wrapper iframe,
.ref-video-wrapper video {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border: 0;
}

.ref-video-portrait-wrapper {
    max-width: 440px;
    margin: 16px auto 20px;
    border-radius: 8px;
    overflow: hidden;
    background: #000;
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.45);
}

.ref-video-portrait-wrapper video {
    display: block;
    width: 100%;
    max-height: 560px;
    background: #000;
    outline: none;
}

.ref-comment-block {
    background: rgba(0, 5, 5, 0.55);
    border-left: 3px solid #7970a9;
    border-radius: 0 8px 8px 0;
    padding: 16px 20px;
    margin-top: 16px;
}

.ref-comment-label {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 0.82rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: #9ba7be;
    margin-bottom: 10px;
}

.ref-comment-label svg {
    width: 16px;
    height: 16px;
    stroke: #7970a9;
}

.ref-comment-text {
    font-size: 1rem;
    line-height: 1.6;
    color: #dbe4f3;
    margin: 0;
}

.ref-comment-text + .ref-comment-text {
    margin-top: 10px;
}

@media (max-width: 640px) {
    .bork-ref-card {
        padding: 16px;
    }
    .bork-header h1 {
        font-size: 1.7rem;
    }
}
</style>

<div class="bork-container">
    <div class="bork-header">
        <h1>Bork — Музыкальные референсы</h1>
        <p class="subtitle">Референсы звукового оформления и видение саунд-дизайна для проекта</p>
    </div>

    <!-- Референс 1 -->
    <div class="bork-ref-card">
        <div class="ref-meta">
            <span class="ref-badge">Референс 1</span>
            <span class="ref-tag">YouTube • Downtempo</span>
        </div>
        <h2 class="ref-title">Lenovo Yoga Slim 7i — Downtempo</h2>

        <div class="ref-video-wrapper">
            <iframe src="https://www.youtube-nocookie.com/embed/Wz7N8SVYSfw"
                title="Lenovo Yoga Slim 7i Ultra Aura Edition"
                allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
                allowfullscreen>
            </iframe>
        </div>

        <div class="ref-comment-block">
            <div class="ref-comment-label">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path></svg>
                <span>Комментарий по саунду</span>
            </div>
            <p class="ref-comment-text">
                Неплохой продуктовый современный даунтемпо, кажется что по настроению нам подходит, немного убрать напор на развитие и больше добавить пространство на нашу структуру.
            </p>
        </div>
    </div>

    <!-- Референс 2 -->
    <div class="bork-ref-card">
        <div class="ref-meta">
            <span class="ref-badge">Референс 2</span>
            <span class="ref-tag">Vimeo • Cinematic / Strings</span>
        </div>
        <h2 class="ref-title">Gucci Beauty Wishes — Глубокие струнные</h2>

        <div class="ref-video-wrapper">
            <iframe src="https://player.vimeo.com/video/932834464"
                title="Gucci Beauty - Gucci Beauty Wishes"
                allow="autoplay; fullscreen; picture-in-picture"
                allowfullscreen>
            </iframe>
        </div>

        <div class="ref-comment-block">
            <div class="ref-comment-label">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path></svg>
                <span>Комментарий по саунду</span>
            </div>
            <p class="ref-comment-text">
                Есть больше акцент не на теплоте а на дороговизне звука с глубокими струнными и развитием в звук с группой, который мне кажется будет давать глубокий контраст на нашем ролике после 15 секунды.
            </p>
        </div>
    </div>

    <!-- Референс 3 -->
    <div class="bork-ref-card">
        <div class="ref-meta">
            <span class="ref-badge">Референс 3</span>
            <span class="ref-tag">Downloads • Flume Electronic</span>
        </div>
        <h2 class="ref-title">Текстурная электроника (Flume style)</h2>

        <div class="ref-video-wrapper">
            <video controls playsinline preload="metadata">
                <source src="/videos/AQMQuUCeNzLDcaZGFxeQPcrNpbYWkz2l9qRp_aoSoWUuWBE9h09LL7IvTH6sFxV.mp4" type="video/mp4">
                Ваш браузер не поддерживает воспроизведение видео.
            </video>
        </div>

        <div class="ref-comment-block">
            <div class="ref-comment-label">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path></svg>
                <span>Комментарий по саунду</span>
            </div>
            <p class="ref-comment-text">
                Это вариант больше к современной электронике, текстура а-ля Flume, мне кажется это тоже может сработать.
            </p>
        </div>
    </div>

    <!-- Референс 4 -->
    <div class="bork-ref-card">
        <div class="ref-meta">
            <span class="ref-badge">Референс 4</span>
            <span class="ref-tag">Telegram Desktop • Luxury Electronic</span>
        </div>
        <h2 class="ref-title">Лакшари звук для премиального продукта</h2>

        <div class="ref-video-portrait-wrapper">
            <video controls playsinline preload="metadata">
                <source src="/videos/AQNtLQUuDxJMUnHX0YyV_MSRgcHyrwQPYNU_4YxNfBSnd1jHsR_gmolZtdaFqE6.mp4" type="video/mp4">
                Ваш браузер не поддерживает воспроизведение видео.
            </video>
        </div>

        <div class="ref-comment-block">
            <div class="ref-comment-label">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path></svg>
                <span>Комментарий по саунду</span>
            </div>
            <p class="ref-comment-text">
                Очень хорошее предложение как можно сделать лакшари звук для дорогого продукта, при этом эксперимент с электроникой идеально дополняет общий визуал.
            </p>
        </div>
    </div>
</div>
{{< /rawhtml >}}
