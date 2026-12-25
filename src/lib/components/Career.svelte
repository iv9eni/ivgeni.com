<script lang="ts">
    import { base } from '$app/paths';
    import { roles } from './roles';

    // Starts the first time half the video is visible.
    function playInView(video: HTMLVideoElement) {
        if (matchMedia('(prefers-reduced-motion: reduce)').matches) return;

        const observer = new IntersectionObserver(
            ([entry]) => {
                if (!entry.isIntersecting) return;
                observer.disconnect();
                // Browsers may refuse autoplay; the poster stays up.
                if (!video.played.length) video.play().catch(() => {});
            },
            { threshold: 0.5 },
        );
        observer.observe(video);
        return () => observer.disconnect();
    }

    function togglePlay(event: MouseEvent) {
        const video = (event.currentTarget as HTMLElement).querySelector(
            'video',
        )!;
        if (video.paused) video.play().catch(() => {});
        else video.pause();
    }
</script>

<main>
    <header>
        <h1>Ivgeni Darinski</h1>
        <p class="muted">Software engineer</p>
    </header>

    <section>
        <h2>Work</h2>
        {#each roles as role (role.company)}
            <article>
                <div class="row">
                    <h3>{role.company}</h3>
                    <span class="muted">{role.dates}</span>
                </div>
                <p>{role.desc}</p>
            </article>
        {/each}
    </section>

    <section>
        <h2>Project</h2>
        <article>
            <h3><a href="https://paperpredict.ivgeni.com">PaperPredict</a></h3>
            <p>
                Prediction market simulator powered by the Kalshi API. No
                account. Your data lives in the browser.
            </p>
            <button
                type="button"
                class="video-toggle"
                aria-label="Play or pause PaperPredict demo"
                onclick={togglePlay}
            >
                <video
                    {@attach playInView}
                    muted
                    loop
                    src="{base}/paperpredict-demo.mp4"
                    poster="{base}/paperpredict-demo.jpg"
                    width="1600"
                    height="852"
                    playsinline
                    preload="none"
                ></video>
            </button>
        </article>
    </section>

    <section>
        <h2>Contact</h2>
        <ul>
            <li><a href="mailto:ivgeni.darinski@outlook.com">Email</a></li>
            <li>
                <a href="https://linkedin.com/in/ivgenidarinski">LinkedIn</a>
            </li>
            <li><a href="https://github.com/iv9eni">GitHub</a></li>
            <li>
                <a href="https://drive.proton.me/urls/FFKNYHC6FW#BxRM8VcFFVL8"
                    >Resume</a
                >
            </li>
        </ul>
    </section>
</main>
