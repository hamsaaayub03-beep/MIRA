<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PlantPal</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>PlantPal</h1>
        <p>Manage your indoor plants easily!</p>
        <button id="themeToggle">Toggle Dark/Light Mode</button>
    </header>

   <section class="add-plant">
        <h2>Add a New Plant</h2>
        <form id="plantForm">
            <input type="text" id="plantName" placeholder="Plant Name" required>
            <input type="text" id="plantSpecies" placeholder="Species" required>
            <input type="number" id="wateringFreq" placeholder="Watering Frequency (days)" required>
            <button type="submit">Add Plant</button>
        </form>
    </section>

  <section class="plant-list">
        <h2>Your Plants</h2>

   <div class="filters">
            <input type="text" id="filterSpecies" placeholder="Filter by Species">
            <input type="number" id="filterFreq" placeholder="Filter by Watering Frequency">
            <button id="clearFilters">Clear Filters</button>
        </div>

  <div id="plantsContainer" class="plants-container"></div>
    </section>

   <script src="script.js"></script>
</body>
</html>
/* General Styles */
* {
    box-sizing: border-box;
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
}

body {
    background-color: #e6f7e6;
    color: #333;
    padding: 20px;
    transition: background 0.3s, color 0.3s;
}

body.dark-mode {
    background-color: #1e1e1e;
    color: #f1f1f1;
}

header {
    text-align: center;
    margin-bottom: 30px;
}

h1 {
    color: #2e7d32;
}

body.dark-mode h1 {
    color: #81c784;
}

button {
    padding: 10px 20px;
    background-color: #2e7d32;
    color: white;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    margin-top: 5px;
}

button:hover {
    background-color: #1b5e20;
}

.add-plant, .plant-list {
    background-color: #fff;
    padding: 20px;
    border-radius: 12px;
    margin-bottom: 20px;
    box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

body.dark-mode .add-plant,
body.dark-mode .plant-list {
    background-color: #2e2e2e;
}

input {
    padding: 10px;
    margin: 5px 0;
    width: 100%;
    border-radius: 6px;
    border: 1px solid #ccc;
}

.plants-container {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
}

.plant-card {
    background-color: #c8e6c9;
    padding: 15px;
    border-radius: 12px;
    width: 200px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

body.dark-mode .plant-card {
    background-color: #388e3c;
    color: #fff;
}

.plant-card h3 {
    margin-bottom: 10px;
    color: #1b5e20;
}

body.dark-mode .plant-card h3 {
    color: #dcedc8;
}

.filters {
    margin-bottom: 15px;
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
}
// Elements
const plantForm = document.getElementById('plantForm');
const plantsContainer = document.getElementById('plantsContainer');
const filterSpecies = document.getElementById('filterSpecies');
const filterFreq = document.getElementById('filterFreq');
const clearFilters = document.getElementById('clearFilters');
const themeToggle = document.getElementById('themeToggle');

// Load plants
let plants = JSON.parse(localStorage.getItem('plants')) || [];

// Display plants
function displayPlants(filter = {}) {
    plantsContainer.innerHTML = '';
    plants.forEach((plant, index) => {
        // Apply filters
        if (filter.species && !plant.species.toLowerCase().includes(filter.species.toLowerCase())) return;
        if (filter.freq && plant.wateringFreq != filter.freq) return;

   const plantCard = document.createElement('div');
        plantCard.classList.add('plant-card');
        plantCard.innerHTML = `
   <h3>${plant.name}</h3>
            <p><strong>Species:</strong> ${plant.species}</p>
            <p><strong>Water every:</strong> ${plant.wateringFreq} day(s)</p>
            <button onclick="deletePlant(${index})">Delete</button>
            <button onclick="remind(${index})">Water Reminder</button>
        `;
        plantsContainer.appendChild(plantCard);
    });
}

// Add plant
plantForm.addEventListener('submit', (e) => {
    e.preventDefault();
    const name = document.getElementById('plantName').value;
    const species = document.getElementById('plantSpecies').value;
    const wateringFreq = document.getElementById('wateringFreq').value;

  plants.push({ name, species, wateringFreq });
    localStorage.setItem('plants', JSON.stringify(plants));
    displayPlants();

  plantForm.reset();
});

// Delete plant
function deletePlant(index) {
    plants.splice(index, 1);
    localStorage.setItem('plants', JSON.stringify(plants));
    displayPlants();
}

// Water reminder
function remind(index) {
    const plant = plants[index];
    alert(`Reminder: Time to water your "${plant.name}"! 🌱`);
}

// Filters
filterSpecies.addEventListener('input', () => displayPlants({ species: filterSpecies.value, freq: filterFreq.value }));
filterFreq.addEventListener('input', () => displayPlants({ species: filterSpecies.value, freq: filterFreq.value }));
clearFilters.addEventListener('click', () => {
    filterSpecies.value = '';
    filterFreq.value = '';
    displayPlants();
});

// Theme toggle
themeToggle.addEventListener('click', () => document.body.classList.toggle('dark-mode'));

// Initial display
displayPlants();
