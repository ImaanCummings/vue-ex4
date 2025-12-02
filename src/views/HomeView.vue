<script setup>
import { ref, computed } from 'vue'

const classes = ref ([
  {
    id : 1,
    Title: "Yoga for Beginners",
    Description: "A gentle introduction to yoga, focusing on basic poses and breathing techniques.",
    Date: "Wednesday, 3rd December 2025",
    Time: "06:00 PM",
    Duration: "60 minutes",
    Instructor: "Alice Smith",
    Location: "Main Studio",
    Button: "Sign Up"
  },
  {
    id : 2,
    Title: "Pilates Core Strength",
    Description: "Enhance your core strength and flexibility with this Pilates class.",
    Date: "Thursday, 4th December 2025",
    Time: "11:00 AM",
    Duration: "60 minutes",
    Instructor: "Alexa Johnson",
    Location: " Studio B",
    Button: "Sign Up"
  },
  {
    id : 3,
    Title: "High-Intensity Spinning",
    Description: "An energetic spinning class designed to boost cardiovascular fitness.",
    Date: "Saturday, 6th December 2025",
    Time: "09:30 AM",
    Duration: "60 minutes",
    Instructor: "Coach Lee",
    Location: " Studio A",
    Button: "Sign Up"
  },
])

const deleteClassSession = (id) => {
  classes.value = classes.value.filter(classItem => classItem.id !== id);
}


const form = ref({
  attendeeName: '',
  instructor: 'Alice Smith',
  classType: 'yoga',
  date: '',
  time: '',
  capacity: 1,
})

const classTitles = {
  yoga: 'Yoga for Beginners',
  pilates: 'Pilates Core Strength',
  spinning: 'High-Intensity Spinning'
}

const nextId = () => {
  return classes.value.length ? Math.max(...classes.value.map(c => c.id)) + 1 : 1
}

const isFormValid = computed(() => {
  const f = form.value
  return f.attendeeName.trim() !== '' &&
         f.instructor !== '' &&
         f.classType !== '' &&
         f.date !== '' &&
         f.time !== ''
})

const addClass = () => {
  if (!isFormValid.value) return 
  const id = nextId()
  classes.value.push({
    id,
    Title: classTitles[form.value.classType] ?? form.value.classType,
    Description: `${classTitles[form.value.classType] ?? ''}`,
    Date: form.value.date || '',
    Time: form.value.time || '',
    Duration: '60 minutes',
    Instructor: form.value.instructor,
    Location: 'Main Studio',
    Button: 'Add Class'
  })

  form.value.attendeeName = ''
  form.value.classType = 'yoga'
  form.value.instructor = 'Alice Smith'
  form.value.date = ''
  form.value.time = ''
  form.value.capacity = 1
}

const totalSessions = computed(() => classes.value.length)
</script>

<template>
<div class="welcome-container">
  <h1 class="title">FlexZone Fitness</h1>
  <p>🏋️‍♂️🔥🧘‍♂️💪</p>
  <br>
  <p>Whether you're looking to find your balance and reduce stress with our mindful yoga and pilates classes or ready to torch calories and build endurance in an energetic spinning session, we have the perfect class for you.</p>
</div>


 <div class="schedule-container">
    <h2>This Week's Schedule</h2>
     <span class="count-badge">Sessions: {{ totalSessions }}</span>
    <div v-if="classes.length > 0">
      <div v-for="classItem in classes" :key="classItem.id" class="class-card">
        {{ classItem.name }} {{ classItem.time }}
      </div>
    </div>
    
    <div v-else class="empty-state-message">
      <p>🧘‍♀️Oops! No sessions scheduled.</p>
    </div>
    
  </div>

<div class="sessions">
  <div class="card"
  v-for ="classItem in classes"
  :key="classItem.Title"
  >
  <div class="card-info">
    <h2>{{ classItem.Title }}</h2>
    <p>{{ classItem.Description }}</p>
    <p><strong>Date:</strong> {{ classItem.Date }}</p>
    <p><strong>Time:</strong> {{ classItem.Time }}</p>
    <p><strong>Duration:</strong> {{ classItem.Duration }}</p>
    <p><strong>Instructor:</strong> {{ classItem.Instructor }}</p>
    <p><strong>Location:</strong> {{ classItem.Location }}</p>
    <div class="card-button">
      <button
        @click="deleteClassSession(classItem.id)"
        class="cancel-button"
      >
        Cancel Session
      </button>
    </div>
   </div>
 </div>
</div>

<div class="form">
  <h2>Add New Class</h2>
  <label for="name">Name: </label><input type="text" v-model="form.attendeeName" required>
  <br>
  <label for="coach">Coach: </label>
  <select name="coach" id="coach" v-model="form.instructor">
    <option value="Alice">Coach Alice</option>
    <option value="Alexa">Coach Alexa</option>
    <option value="Lee">Coach Lee</option>
    <option value="Jordan">Coach Jordan</option>
    <option value="Zoe">Coach Kim</option>
  </select>
  <br> 
  <label for="class">Select Class: </label>
  <select name="classes" id="classes" v-model="form.classType">
    <option value="yoga">Yoga</option>
    <option value="pilates">Pilates</option>
    <option value="spinning">Spinning</option>
  </select>
  <br>
  <label for="date">Date: </label><input type="date" v-model="form.date" required min="2025-12-01">
  <br>
  <label for="time">Time: </label><input type="time" v-model="form.time">
  <br>
  <label for="capacity">Capacity: </label><input type="number" v-model="form.capacity">
  <br>
  
 
  <button type="submit" @click="addClass">Add Class</button>
</div>
</template>


<style>
.count-badge {
  background-color: #1f4bb37f;
  color: rgb(0, 0, 0);
  padding: 5px 10px;
  border-radius: 10px;
  font-size: 14px;
  margin-left: 10px;
}
.message {
  text-align: center;
  font-size: 24px;
  margin-top: 30px;
}

.cancel-button {
  background-color: #e61111;
  color: white;
  border: none;
  padding: 10px 15px;
  border-radius: 5px;
  cursor: pointer;
}
.date-select {
  margin-bottom: 15px;
}

.welcome-container {
  text-align: center;
  background-color: rgba(31, 75, 179, 0.43);
  padding: 30px;
  border-radius: 15px;
  margin: 20px auto;
  max-width: 1200px;
}

.form {
  margin: 20px auto;
  padding: 20px;
  border: 2px solid #ccc;
  border-radius: 10px;
  max-width: 400px;
  background-color: rgba(31, 75, 179, 0.43);;
}

label {
  display: block;
  margin-top: 20px;
  font-size: 16px;  
  font-weight: bold;

}

button {
  margin-top: 10px;
  padding: 10px 20px;
  background-color: #449e47;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

.cancel-button:hover {
  background-color: #c50000;
}

button:hover {
  background-color: #45a049;
}

select, input[type="text"], input[type="email"] {
  width: 100%;
  padding: 8px;
  margin-top: 5px;
  margin-bottom: 15px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
}

.sessions {
  justify-content: center;
  gap: 20px;
  margin: 20px auto;
  max-width: 1200px;
}

.card {
  background-color: #f4f4f4;
  border-radius: 10px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
  padding: 20px;
  width: 300px;
  margin-bottom: 20px;
  display: inline-block;
  vertical-align: top;
  margin-right: 60px;
}

body {
  font-family: Arial, sans-serif;
  background-color: #e0e0e0;
  margin: 0;
  padding: 20px;
}

.schedule-container {
  border-radius: 10px;
  padding: 20px;
  max-width: 800px;
  margin: 20px auto;
  text-align: center;
  font-size: 18px;
  margin-top: 30px;
}

.empty-state-message {
  font-size: 20px;
  color: #777;
  margin-top: 20px;
}
</style>