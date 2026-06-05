<script>
  import { fly, scale } from 'svelte/transition';
  import FloatingHeart from './FloatingHeart.svelte';

  let hearts = $state([
    { id: 1, top: '20px', left: '5%', delay: 0 },
    { id: 2, top: '60px', left: '90%', delay: 1 },
    { id: 3, top: '40px', left: '80%', delay: 2 },
    { id: 4, top: '100px', left: '15%', delay: 3 },
    { id: 5, top: '150px', left: '70%', delay: 4 },
    { id: 6, top: '80px', left: '30%', delay: 5 }
  ]);

  let dynamicHearts = $state([]);
  let nextId = $state(hearts.length + 1);

  function addHeart(event) {
    if (event.target.closest('.nav-btn')) return;

    const rect = event.currentTarget.getBoundingClientRect();
    const x = event.clientX - rect.left;
    const y = event.clientY - rect.top;

    const newHeart = {
      id: nextId++,
      top: `${y}px`,
      left: `${x}px`,
      delay: 0,
      temporary: true
    };

    dynamicHearts = [...dynamicHearts, newHeart];

    // Удаляем сердечко после анимации
    setTimeout(() => {
      dynamicHearts = dynamicHearts.filter(h => h.id !== newHeart.id);
    }, 6000);
  }

  function handleButtonClick(buttonName) {
    console.log(`Выбрано: ${buttonName}`);
  }
</script>

<header class="valentine-header" onclick={addHeart}>
 
</header>

<style>
  .valentine-header {
    background:linear-gradient(to right, red, rgb(138, 5, 5));
    color: white;
    padding: 1.6rem;
    position: relative;
    overflow: hidden;
    box-shadow: 0 4px 20px rgba(255, 10, 10, 0.3);
    min-height: 10px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    border-bottom: 8px solid #e22626;
    cursor: pointer;
  }
  </style>