<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,
initial-scale=1.0">
<link rel="stylesheet" href="styles.css">
<link rel="stylesheet"
href="https://fonts.googleapis.com/icon?family=Material+I
cons">
<title>Lista de Compras</title>
</head>
<body>

<div id="taskContainer">
<h1>Lista de Compras</h1>
<div class="inputContainer">
<input type="text" id="newItemInput"
placeholder="Inserta un nuevo ítem">
<button id="addItemBtn">Agregar</button>
</div>
<ul id="itemsList">
<!-- Aquí se agregarán los ítems -->
</ul>
</div>
<script src="script.js"></script>
</body>
</html>

body {
font-family: Arial, sans-serif;
background-color: #f8f8f8;
margin: 0;
padding: 0;
display: flex;
justify-content: center;
align-items: center;
height: 100vh;
}
#taskContainer {
width: 400px;
background-color: #fff;
border-radius: 8px;
box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
padding: 20px;
}
h1 {
text-align: center;
color: #FF5722;
}
.inputContainer {
display: flex;
align-items: center;
margin-bottom: 10px;
}

input[type="text"] {
flex: 1;
padding: 10px;
margin-right: 10px;
border: 1px solid #ccc;
border-radius: 5px;
font-size: 16px;
}
.inputContainer button {
padding: 10px;
background-color: #FF5722;
color: #fff;
border: none;
border-radius: 5px;
cursor: pointer;
font-size: 16px;
transition: background-color 0.3s;
}
inputContainer button:hover {
background-color: #E64A19;
}
ul {
list-style-type: none;
padding: 0;
}
li {
padding: 10px;
border-bottom: 1px solid #eee;
display: flex;
align-items: center;
}
li:last-child {
border-bottom: none;
}
.completed {
text-decoration: line-through;
color: #999;
}
.completeBtn, .deleteBtn {
background-color: transparent;
border: none;
font-size: 16px;
cursor: pointer;
}

.completeBtn:hover, .deleteBtn:hover {
color: #FF5722;
}
.material-icons {
font-size: 24px;
color: black;
cursor: pointer;
transition: color 0.3s;
}
.material-icons:hover {
color: #FF5722;
}
.deleteBtn {
order: 3;
}
document.addEventListener('DOMContentLoaded', function() {
    const newItemInput = document.getElementById('newItemInput');
    const addItemBtn = document.getElementById('addItemBtn');
    const itemsList = document.getElementById('itemsList');

    function addItem() {
        const itemText = newItemInput.value.trim();
        if (itemText === '') {
            return;
        }

        const listItem = document.createElement('li');
        listItem.innerHTML = `
            <span>${itemText}</span>
            <button class="completeBtn material-icons">check_circle</button>
            <button class="deleteBtn material-icons">delete</button>
        `;

        const completeBtn = listItem.querySelector('.completeBtn');
        const deleteBtn = listItem.querySelector('.deleteBtn');
		const itemSpan = listItem.querySelector('span');

        completeBtn.addEventListener('click', function() {
            itemSpan.classList.toggle('completed');
        });

        deleteBtn.addEventListener('click', function() {
            listItem.remove();
        });

        itemsList.appendChild(listItem);
        newItemInput.value = '';
    }

    addItemBtn.addEventListener('click', addItem);

    newItemInput.addEventListener('keypress', function(event) {
        if (event.key === 'Enter') {
            addItem();
        }
    });
});
