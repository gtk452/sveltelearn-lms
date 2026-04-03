<script>
  import { onMount, onDestroy } from 'svelte'

  let courses = []
  let notifications = []
  let ws

  onMount(() => {
    courses = [
      { id: 1, title: 'React Advanced Patterns', progress: 75, lessons: 24, completed: 18 },
      { id: 2, title: 'Svelte Masterclass',       progress: 45, lessons: 20, completed: 9 },
      { id: 3, title: 'Node.js for Frontend Devs', progress: 90, lessons: 16, completed: 14 },
    ]

    // WebSocket for live notifications
    try {
      ws = new WebSocket('ws://localhost:8080')
      ws.onmessage = (e) => {
        const data = JSON.parse(e.data)
        notifications = [data, ...notifications].slice(0, 5)
      }
    } catch (e) {
      console.log('WebSocket not available in demo mode')
    }
  })

  onDestroy(() => ws && ws.close())
</script>

<main aria-label="LMS Dashboard">
  <h1>My Learning Dashboard</h1>

  <section aria-labelledby="courses-heading">
    <h2 id="courses-heading">Your Courses</h2>
    {#each courses as course (course.id)}
      <article class="course-card">
        <h3>{course.title}</h3>
        <p>{course.completed} / {course.lessons} lessons</p>
        <progress value={course.progress} max="100" aria-label="{course.title} is {course.progress}% complete" />
        <span class="percent">{course.progress}%</span>
      </article>
    {/each}
  </section>

  <aside aria-live="polite" aria-label="Live Notifications">
    <h2>Notifications</h2>
    {#each notifications as note (note.id)}
      <p class="notification" role="status">{note.message}</p>
    {:else}
      <p style="color:#888">No new notifications</p>
    {/each}
  </aside>
</main>

<style>
  main { font-family: sans-serif; padding: 2rem; background: #0f0f1a; color: #f0f0f0; min-height: 100vh; }
  h1 { color: #a855f7; margin-bottom: 1.5rem; }
  .course-card { background: rgba(255,255,255,0.05); border-radius: 12px; padding: 1.25rem; margin-bottom: 1rem; }
  progress { width: 100%; margin: 0.5rem 0; accent-color: #a855f7; }
  .percent { font-size: 0.85rem; color: #a855f7; }
  .notification { background: rgba(6,182,212,0.1); border-left: 3px solid #06b6d4; padding: 0.5rem 1rem; margin: 0.5rem 0; border-radius: 4px; }
</style>
