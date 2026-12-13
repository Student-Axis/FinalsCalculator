
<script lang="ts">
  import { onMount } from "svelte";
  import { MetaTags } from "svelte-meta-tags";
  import { GoogleAnalytics } from "hyunseung-svelte-google-analytics";
  import { ContentSwitcher, Switch } from "carbon-components-svelte";

  import Finals from "@/lib/Finals.svelte";
  import Grade from "@/lib/Grade.svelte";

  import { registerSW } from "@/utils/register-sw";
  import { SetUser } from "@/utils/analytics";
  import { initializeFirebasePerformance } from "@/utils/firebase";

  import { _, currentLocale } from "@/i18n/i18n";

  import { additionalLinkTags, additionalMetaTags } from "@/config/language";
  import { properties, configurations } from "@/config/ga";

  registerSW();
  SetUser();
  initializeFirebasePerformance();

  let isOnline = true;
  let selectedIndex = 0;
  let showSurveyDialog = false;
  let hasInitialized = false;
  let hideContentSwitcher = false;
  let isIOS = false;

  const surveyUrl =
    "https://docs.google.com/forms/d/e/1FAIpQLScyPxWvHMSzdzQKNxK_LYK14VpKh2WWD0bOjIN_ZRXzdsy-3A/viewform?usp=sharing";

  onMount(() => {
    document.documentElement.lang = currentLocale;

    const handleOffline = () => {
      isOnline = false;
    };

    const handleOnline = () => {
      isOnline = true;
    };

    window.addEventListener("offline", handleOffline);
    window.addEventListener("online", handleOnline);

    // Detect iOS devices, including iPads running desktop-mode Safari
    isIOS =
      /iPad|iPhone|iPod/.test(navigator.userAgent) ||
      (navigator.platform === "MacIntel" && navigator.maxTouchPoints > 1);

    const params = new URLSearchParams(window.location.search);
    const tab = params.get("tab");

    // A valid tab parameter hides the ContentSwitcher
    hideContentSwitcher = tab === "finals" || tab === "grade";

    // Initialize selected tab
    selectedIndex = tab === "grade" ? 1 : 0;

    // Initialize survey dialog (hidden on iOS)
    showSurveyDialog =
      !isIOS && !localStorage.getItem("survey-dismissed");

    hasInitialized = true;

    return () => {
      window.removeEventListener("offline", handleOffline);
      window.removeEventListener("online", handleOnline);
    };
  });

  // Update URL when switching tabs manually
  $: if (hasInitialized && !hideContentSwitcher) {
    const url = new URL(window.location.href);

    url.searchParams.set(
      "tab",
      selectedIndex === 1 ? "grade" : "finals"
    );

    window.history.replaceState({}, "", url);
  }

  function dismissSurvey() {
    showSurveyDialog = false;
  }

  function neverShowSurvey() {
    localStorage.setItem("survey-dismissed", "true");
    showSurveyDialog = false;
  }
</script>

<GoogleAnalytics {properties} {configurations}></GoogleAnalytics>

<MetaTags
  title={$_("title")}
  description={$_("description")}
  {additionalMetaTags}
  {additionalLinkTags}
></MetaTags>

<img
  src="/icon.png"
  alt="logo"
  width="100px"
  style={isOnline ? "display: none" : "display: initial; margin-bottom: 20px;"}
/>

{#if isOnline}
  <main>
    {#if !hideContentSwitcher}
      <ContentSwitcher bind:selectedIndex size="xl">
        <Switch text={$_("expected_finals_score")} />
        <Switch text={$_("total_grade")} />
      </ContentSwitcher>

      <br />
    {/if}

    {#if selectedIndex === 0}
      <Finals></Finals>
    {:else if selectedIndex === 1}
      <Grade></Grade>
    {/if}
  </main>
{:else}
  <h1>{$_("offline")}</h1>
{/if}

{#if showSurveyDialog && !isIOS}
  <div class="dialog-overlay">
    <div class="survey-dialog">
      <button class="close-btn" on:click={dismissSurvey}>
        &times;
      </button>

      <div class="survey-icon">📊</div>

      <h2>잠깐! 설문조사에 참여해주세요</h2>

      <p>
        더 나은 기말고사 계산기를 만들기 위해 여러분의 의견을 듣고 싶습니다.
      </p>

      <a
        href={surveyUrl}
        target="_blank"
        rel="noopener noreferrer"
        class="survey-button"
      >
        설문조사 참여하기 ↗
      </a>

      <button class="never-button" on:click={neverShowSurvey}>
        다시 보지 않기
      </button>
    </div>
  </div>
{/if}

<style>
  .dialog-overlay {
    position: fixed;
    inset: 0;
    z-index: 9999;
    background: rgba(0, 0, 0, 0.45);
    backdrop-filter: blur(4px);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
    animation: fadeIn 0.2s ease;
  }

  .survey-dialog {
    position: relative;
    background: white;
    color: #222;
    border-radius: 20px;
    padding: 35px 28px 25px;
    width: 100%;
    max-width: 400px;
    text-align: center;
    box-shadow: 0 15px 50px rgba(0, 0, 0, 0.2);
    animation: slideUp 0.25s ease;
  }

  .survey-icon {
    font-size: 38px;
    margin-bottom: 15px;
  }

  .survey-dialog h2 {
    font-size: 21px;
    font-weight: 700;
    margin-bottom: 12px;
  }

  .survey-dialog p {
    color: #666;
    font-size: 14px;
    line-height: 1.7;
    margin-bottom: 25px;
  }

  .survey-button {
    display: block;
    background: #1976d2;
    color: white;
    text-decoration: none;
    padding: 14px;
    border-radius: 10px;
    font-weight: 600;
    transition: background 0.2s;
  }

  .survey-button:hover {
    background: #1565c0;
  }

  .never-button {
    margin-top: 16px;
    border: none;
    background: none;
    color: #888;
    cursor: pointer;
    font-size: 13px;
  }

  .close-btn {
    position: absolute;
    top: 12px;
    right: 16px;
    border: none;
    background: none;
    font-size: 26px;
    color: #999;
    cursor: pointer;
  }

  @keyframes fadeIn {
    from {
      opacity: 0;
    }
    to {
      opacity: 1;
    }
  }

  @keyframes slideUp {
    from {
      opacity: 0;
      transform: translateY(15px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }
</style>
