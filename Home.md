``Welcome to the Favorite Links wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Favorite Pages</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #eaf6f6;
            color: #333;
        }

        header {
            background-color: #4a5fab;
            color: white;
            padding: 1rem 2rem;
            text-align: center;
            position: relative;
        }

        main {
            margin: 2rem auto;
            padding: 1rem;
            max-width: 800px;
            background-color: white;
            border-radius: 5px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        }

        .search-box {
            margin-bottom: 1rem;
            display: flex;
            justify-content: center;
        }

        .search-box input {
            width: 70%;
            padding: 0.5rem;
            border: 1px solid #ccc;
            border-radius: 5px;
        }

        .controls {
            text-align: center;
            margin-bottom: 1rem;
        }

        .controls button {
            margin: 0 5px;
            padding: 0.5rem 1rem;
            border: none;
            background-color: #4a5fab;
            color: white;
            border-radius: 5px;
            cursor: pointer;
        }

        .controls button:hover {
            background-color: #3a4b9a;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 1rem;
            table-layout: auto;
        }

        table, th, td {
            border: 1px solid #ccc;
        }

        th, td {
            padding: 0.8rem;
            text-align: left;
        }

        th {
            background-color: #4a5fab;
            color: white;
            cursor: pointer;
        }

        footer {
            margin-top: 2rem;
            text-align: center;
            padding: 1rem 0;
            background-color: #eaf6f6;
        }

        footer a {
            color: #4a5fab;
            text-decoration: none;
        }

        .favorite {
            background-color: #ffefc1;
        }

        .tabs {
            text-align: center;
            margin-top: 1rem;
        }

        .tabs a {
            margin: 0 10px;
            color: #4a5fab;
            text-decoration: none;
            font-weight: bold;
        }

        .tabs a:hover {
            text-decoration: underline;
        }

        .social-widgets {
            text-align: center;
            margin-top: 1rem;
        }

        .social-widgets a {
            margin: 0 10px;
            color: #4a5fab;
            text-decoration: none;
            font-size: 1.2rem;
        }

        .social-widgets a:hover {
            color: #3a4b9a;
        }
    </style>
</head>
<body>

<header>
    <h1>Favorite Pages</h1>
</header>

<div class="tabs">
    <a href="#">Privacy</a>
    <a href="#">Security</a>
    <a href="#">Contact Us</a>
    <a href="#">About Us</a>
</div>

<main>
    <div class="search-box">
        <input type="text" id="searchInput" placeholder="Search or jump to a URL..." oninput="searchURLs()">
    </div>

    <div class="controls">
        <button onclick="addRow()">Add Row</button>
        <button onclick="sortTable()">Sort Alphabetically</button>
    </div>

    <table id="urlTable">
        <thead>
            <tr>
                <th>Website Name</th>
                <th>Description</th>
                <th>URL</th>
                <th>Actions</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td contenteditable="true">Example Site</td>
                <td contenteditable="true">A great example of a website.</td>
                <td contenteditable="true"><a href="https://example.com" target="_blank">https://example.com</a></td>
                <td>
                    <button onclick="deleteRow(this)">Delete</button>
                    <button onclick="toggleFavorite(this)">Favorite</button>
                </td>
            </tr>
        </tbody>
    </table>
</main>

<div class="social-widgets">
    <a href="#" target="_blank">Facebook</a>
    <a href="#" target="_blank">TikTok</a>
    <a href="#" target="_blank">Twitter</a>
    <a href="#" target="_blank">Reddit</a>
    <a href="#" target="_blank">Instagram</a>
</div>

<footer>
    <p>Support us with a <a href="#" target="_blank">donation</a>!</p>
    <p>Share: 
        <a href="#" target="_blank">OneDrive</a> |
        <a href="#" target="_blank">SharePoint</a> |
        <a href="#" target="_blank">Google Drive</a>
    </p>
</footer>

<script>
    function searchURLs() {
        const input = document.getElementById('searchInput').value.toLowerCase();
        const table = document.getElementById('urlTable');
        const rows = table.getElementsByTagName('tr');

        for (let i = 1; i < rows.length; i++) { // Skip header row
            const cells = rows[i].getElementsByTagName('td');
            let match = false;

            for (let j = 0; j < cells.length; j++) {
                if (cells[j].textContent.toLowerCase().includes(input)) {
                    match = true;
                    break;
                }
            }

            rows[i].style.display = match ? '' : 'none';
        }
    }

    function addRow() {
        const table = document.getElementById('urlTable').getElementsByTagName('tbody')[0];
        const newRow = table.insertRow();

        const cell1 = newRow.insertCell(0);
        const cell2 = newRow.insertCell(1);
        const cell3 = newRow.insertCell(2);
        const cell4 = newRow.insertCell(3);

        cell1.contentEditable = "true";
        cell2.contentEditable = "true";
        cell3.contentEditable = "true";
        cell4.innerHTML = '<button onclick="deleteRow(this)">Delete</button> <button onclick="toggleFavorite(this)">Favorite</button>';
    }

    function sortTable() {
        const table = document.getElementById('urlTable');
        const rows = Array.from(table.getElementsByTagName('tr')).slice(1); // Exclude header

        rows.sort((a, b) => {
            const textA = a.cells[0].textContent.toLowerCase();
            const textB = b.cells[0].textContent.toLowerCase();
            return textA.localeCompare(textB);
        });

        rows.forEach(row => table.appendChild(row)); // Re-append in sorted order
    }

    function deleteRow(button) {
        const row = button.parentElement.parentElement;
        row.parentElement.removeChild(row);
    }

    function toggleFavorite(button) {
        const row = button.parentElement.parentElement;
        row.classList.toggle('favorite');
    }
</script>

</body>
</html>

