<script lang="ts">
  import { onMount } from "svelte";

  let isPopping = $state(false);
  let popTimer: ReturnType<typeof setTimeout>;
  let theme = $state<"light" | "dark">(
    typeof document !== "undefined" && document.documentElement.dataset.theme === "light" ? "light" : "dark"
  );

  onMount(() => {
    const saved = localStorage.getItem("theme");
    theme = saved === "light" || saved === "dark" ? saved : "dark";
    document.documentElement.dataset.theme = theme;
  });

  function toggleTheme() {
    const root = document.documentElement;
    theme = theme === "dark" ? "light" : "dark";
    root.classList.add("theme-transitioning");
    root.dataset.theme = theme;
    localStorage.setItem("theme", theme);

    isPopping = false;
    window.clearTimeout(popTimer);
    requestAnimationFrame(() => {
      requestAnimationFrame(() => {
        isPopping = true;
        popTimer = window.setTimeout(() => {
          isPopping = false;
        }, 520);
      });
    });

    window.setTimeout(() => {
      root.classList.remove("theme-transitioning");
    }, 360);
  }
</script>

<button
  class="theme-toggle"
  class:theme-pop={isPopping}
  type="button"
  onclick={toggleTheme}
  aria-label="Toggle color theme"
  title="Toggle theme"
>
  <span class="material-symbols-rounded theme-icon sun-icon" class:icon-visible={theme === "dark"} aria-hidden="true">light_mode</span>
  <span class="material-symbols-rounded theme-icon moon-icon" class:icon-visible={theme === "light"} aria-hidden="true">dark_mode</span>
</button>

<style>
  .theme-toggle {
    position: relative;
    display: inline-grid;
    width: 44px;
    height: 44px;
    place-items: center;
    border: 0;
    border-radius: 999px;
    color: var(--m3c-on-surface);
    background: var(--m3c-surface-container-high);
    cursor: pointer;
    transition:
      background-color 280ms cubic-bezier(.2, 0, 0, 1),
      color 280ms cubic-bezier(.2, 0, 0, 1),
      box-shadow 280ms cubic-bezier(.2, 0, 0, 1) !important;
    transform: scale(1);
    transform-origin: center;
    -webkit-tap-highlight-color: transparent;
  }

  .theme-toggle.theme-pop {
    animation: theme-toggle-pop 520ms cubic-bezier(.2, .9, .25, 1) both;
  }

  @keyframes theme-toggle-pop {
    0% { transform: scale(1); }
    22% { transform: scale(.91); }
    58% { transform: scale(1.045); }
    78% { transform: scale(.99); }
    100% { transform: scale(1); }
  }

  .theme-icon {
    position: absolute;
    display: block;
    opacity: 0;
    transform: rotate(-75deg) scale(.55);
    transition:
      opacity 180ms cubic-bezier(.2, 0, 0, 1),
      transform 460ms cubic-bezier(.2, .9, .25, 1) !important;
    will-change: opacity, transform;
  }

  .sun-icon.icon-visible,
  .moon-icon.icon-visible {
    opacity: 1;
    transform: rotate(0) scale(1);
  }

  :global(html[data-theme="light"]) .sun-icon.icon-visible {
    opacity: 0;
    transform: rotate(75deg) scale(.55);
  }

  :global(html[data-theme="light"]) .moon-icon {
    opacity: 1;
    transform: rotate(0) scale(1);
  }

  .theme-toggle:active {
    transform: scale(.94);
  }

  .material-symbols-rounded {
    font-size: 21px;
    font-variation-settings: "FILL" 0, "wght" 500, "GRAD" 0, "opsz" 24;
  }

  @media (prefers-reduced-motion: reduce) {
    .theme-toggle,
    .theme-icon {
      animation: none !important;
      transition: none !important;
    }
  }
</style>
