<!-- src/routes/date/+page.svelte (или где у тебя Date) -->
<script>
  import { fade } from 'svelte/transition';
  import DecorativeHearts from '$lib/components/DecorativeHearts.svelte';
  import LoveCounter from '$lib/components/LoveCounter.svelte';
  import LoveLine from '$lib/components/LoveLine.svelte';

  // Дата вечеринки - 13 июня 2026, 14:00 (Бишкекское время)
  const partyDate = new Date(2026, 5, 13, 14, 0, 0); // Месяцы с 0 (июнь = 5)
  
  // Логика счетчика времени
  let now = $state(new Date());
  let isPartyTime = $state(false);

  $effect(() => {
    const id = setInterval(() => {
      now = new Date();
      isPartyTime = now >= partyDate;
    }, 1000);
    
    return () => clearInterval(id);
  });

  const diff = $derived.by(() => {
    const delta = Math.max(0, partyDate - now);
    
    const days = Math.floor(delta / 86400000);
    const hours = Math.floor(delta / 3600000) % 24;
    const minutes = Math.floor(delta / 60000) % 60;
    const seconds = Math.floor(delta / 1000) % 60;

    return { days, hours, minutes, seconds };
  });
</script>

<section class="date" in:fade>
  <DecorativeHearts />

  {#if isPartyTime}
    <div class="party-message" in:fade>
      <h2 class="party-title">🎉 Время вечеринки! 🎊</h2>
      <p class="party-text">Вечеринка уже началась! Веди себя хорошо и получай удовольствие! 🎂🎈</p>
    </div>
  {:else}
    <h2 class="title">До дня рождения осталось</h2>

    <LoveCounter 
      days={diff.days} 
      hours={diff.hours} 
      minutes={diff.minutes} 
      seconds={diff.seconds} 
    />

    <p class="since">
      до 13 июня, 14:00
      <span class="heart-icon">🎂</span>
    </p>

    <LoveLine />
  {/if}
</section>

<style>
  :global(*) {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    -webkit-tap-highlight-color: transparent;
  }

  .date {
    text-align: center;
    padding: 2.5rem 1.5rem;
    background: linear-gradient(145deg, rgba(255, 255, 255, 0.95) 0%, rgba(255, 250, 252, 0.98) 100%);
    border-radius: 32px;
    box-shadow: 
      0 20px 40px rgba(204, 0, 0, 0.12),
      0 8px 16px rgba(204, 0, 0, 0.08),
      inset 0 1px 0 rgba(255, 255, 255, 0.6);
    max-width: 900px;
    width: 100%;
    position: relative;
    overflow: hidden;
    border: 1px solid rgba(204, 0, 0, 0.2);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
  }

  .date::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 6px;
    background: linear-gradient(90deg, 
      #cc0000 0%, 
      #ff4444 25%, 
      #ff6666 50%, 
      #ff4444 75%, 
      #cc0000 100%);
    border-radius: 32px 32px 0 0;
  }

  .title {
    color: #cc0000;
    font-size: clamp(1.8rem, 5vw, 2.8rem);
    margin-bottom: 2.5rem;
    font-weight: 700;
    letter-spacing: -0.5px;
    position: relative;
    z-index: 1;
    text-shadow: 0 2px 4px rgba(204, 0, 0, 0.1);
  }

  .since {
    color: #cc0000;
    font-size: clamp(1.1rem, 3vw, 1.4rem);
    margin-bottom: 2.5rem;
    font-weight: 500;
    position: relative;
    z-index: 1;
    background: linear-gradient(135deg, #ff4444 0%, #cc0000 100%);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    display: inline-block;
    padding: 0.5rem 1.5rem;
    border-radius: 50px;
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 100, 100, 0.4);
  }

  .party-message {
    animation: celebration 0.6s ease-out;
  }

  .party-title {
    color: #cc0000;
    font-size: clamp(2rem, 6vw, 3.5rem);
    margin-bottom: 2rem;
    font-weight: 800;
    letter-spacing: 0.5px;
    position: relative;
    z-index: 1;
    animation: bounce 0.6s ease-out;
  }

  .party-text {
    color: #cc0000;
    font-size: clamp(1.2rem, 3vw, 1.6rem);
    margin-bottom: 2rem;
    font-weight: 500;
    position: relative;
    z-index: 1;
    line-height: 1.6;
  }

  @keyframes celebration {
    0% {
      opacity: 0;
      transform: scale(0.8);
    }
    100% {
      opacity: 1;
      transform: scale(1);
    }
  }

  @keyframes bounce {
    0% {
      transform: translateY(-20px);
      opacity: 0;
    }
    100% {
      transform: translateY(0);
      opacity: 1;
    }
  }

  .heart-icon {
    animation: spin 2s linear infinite;
    display: inline-block;
    margin-left: 0.5rem;
  }

  @keyframes spin {
    0%, 100% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
  }

  /* iOS/Safari оптимизации */
  @supports (-webkit-touch-callout: none) {
    .date {
      -webkit-overflow-scrolling: touch;
    }
  }

  /* Адаптивность для мобильных */
  @media (max-width: 768px) {
    .date {
      padding: 2rem 1.2rem;
      border-radius: 24px;
    }
  }

  @media (max-width: 480px) {
    .date {
      padding: 1.8rem 1rem;
    }

    .since {
      font-size: 1.1rem;
      padding: 0.4rem 1.2rem;
    }
  }
</style>
