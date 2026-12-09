
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Student ID Card Generator</title>

<!-- PDF Library -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>

<style>
* {
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #7FFFD4;
    margin: 0;
    padding: 20px;
}

h1 {
    text-align: center;
    color: #0756a8;
}

.container {
    max-width: 500px;
    margin: auto;
    background: white;
    padding: 20px;
    border-radius: 12px;
}

label {
    font-weight: bold;
    display: block;
    margin-top: 10px;
}

input, select {
    width: 100%;
    padding: 10px;
    margin: 8px 0 15px;
    border: 1px solid #ccc;
    border-radius: 6px;
    font-size: 15px;
}

button {
    padding: 12px 20px;
    border: none;
    border-radius: 6px;
    color: white;
    background: #0756a8;
    cursor: pointer;
    margin: 5px;
    font-size: 15px;
}

button:hover {
    opacity: 0.85;
}

#card {
    display: none;
    width: 340px;
    max-width: 100%;
    margin: 25px auto;
    border: 2px solid #0756a8;
    background: white;
    text-align: center;
}

.card-header {
    background: #0756a8;
    color: white;
    padding: 10px;
}

.card-header h3 {
    margin: 5px;
}

#studentPhoto {
    width: 100px;
    height: 120px;
    object-fit: cover;
    border: 2px solid #0756a8;
    margin: 15px;
}

.details {
    text-align: left;
    padding: 10px 20px;
    line-height: 1.8;
    overflow-wrap: anywhere;
}

.footer {
    background: #0756a8;
    color: white;
    padding: 10px;
}

.buttons {
    text-align: center;
    margin-top: 20px;
}

@media(max-width: 400px) {
    body {
        padding: 10px;
    }

    #card {
        width: 100%;
    }
}

@media print {
    body * {
        visibility: hidden;
    }

    #card, #card * {
        visibility: visible;
    }

    #card {
        display: block !important;
        position: absolute;
        left: 0;
        top: 0;
        margin: 0;
        width: 340px;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
    }
}
</style>
</head>

<body>

<h1>Student ID Card Generator</h1>

<div class="container">

<form id="myForm">

<label>School Name *</label>
<input type="text" id="school"
placeholder="Enter school name" required>

<label>Student Name *</label>
<input type="text" id="studentName"
placeholder="Enter student name" required>

<label>Father's Name *</label>
<input type="text" id="father"
placeholder="Enter father's name" required>

<label>Roll Number *</label>
<input type="text" id="roll"
placeholder="Enter roll number" required>

<label>Class *</label>
<input type="text" id="className"
placeholder="Enter class" required>

<label>Section *</label>
<input type="text" id="section"
placeholder="Enter section" required>

<label>Gender *</label>
<select id="gender" required>
<option value="">Select Gender</option>
<option value="Male">Male</option>
<option value="Female">Female</option>
<option value="Others">Others</option>
</select>

<label>Date of Birth *</label>
<input type="date" id="dob" required>

<label>Address *</label>
<input type="text" id="address"
placeholder="Enter address" required>

<label>Student Photo *</label>
<input type="file" id="photoInput"
accept="image/*" required>

<div class="buttons">
<button type="submit">Create ID Card</button>
</div>

</form>
</div>

<!-- STUDENT ID CARD -->

<div id="card">

<div class="card-header">
<h3 id="cSchool">MY SCHOOL</h3>
<p>STUDENT IDENTITY CARD</p>
</div>

<h3>STUDENT ID CARD</h3>

<img id="studentPhoto" alt="Student Photo">

<div class="details">

<b>Name:</b>
<span id="cName"></span>
<br>

<b>Father's Name:</b>
<span id="cFather"></span>
<br>

<b>Roll Number:</b>
<span id="cRoll"></span>
<br>

<b>Class:</b>
<span id="cClass"></span>
<br>

<b>Section:</b>
<span id="cSection"></span>
<br>

<b>Gender:</b>
<span id="cardGender"></span>
<br>

<b>Date of Birth:</b>
<span id="cDob"></span>
<br>

<b>Address:</b>
<span id="cAddress"></span>

</div>

<div class="footer">
Authorized Signature
</div>

</div>

<!-- ACTION BUTTONS -->

<div class="buttons">

<button type="button" id="printButton"
style="display:none;" onclick="printCard()">
Print ID Card
</button>

<button type="button" id="saveButton"
style="display:none;" onclick="savePDF()">
Save ID Card PDF
</button>

</div>

<script>

let imageData = "";

// PHOTO UPLOAD

document.getElementById("photoInput")
.addEventListener("change", function() {

    const file = this.files[0];

    if (!file) {
        imageData = "";
        return;
    }

    if (!file.type.startsWith("image/")) {
        alert("Please select a valid image!");
        this.value = "";
        imageData = "";
        return;
    }

    const reader = new FileReader();

    reader.onload = function(e) {
        imageData = e.target.result;
    };

    reader.readAsDataURL(file);

});

// CREATE ID CARD

document.getElementById("myForm")
.addEventListener("submit", function(e) {

    e.preventDefault();

    if (!imageData) {
        alert("Please select a student photo!");
        return;
    }

    document.getElementById("studentPhoto").src = imageData;

    document.getElementById("cSchool").innerText =
    document.getElementById("school").value;

    document.getElementById("cName").innerText =
    document.getElementById("studentName").value;

    document.getElementById("cFather").innerText =
    document.getElementById("father").value;

    document.getElementById("cRoll").innerText =
    document.getElementById("roll").value;

    document.getElementById("cClass").innerText =
    document.getElementById("className").value;

    document.getElementById("cSection").innerText =
    document.getElementById("section").value;

    document.getElementById("cardGender").innerText =
    document.getElementById("gender").value;

    document.getElementById("cDob").innerText =
    document.getElementById("dob").value;

    document.getElementById("cAddress").innerText =
    document.getElementById("address").value;

    document.getElementById("card").style.display = "block";

    document.getElementById("printButton").style.display =
    "inline-block";

    document.getElementById("saveButton").style.display =
    "inline-block";

    document.getElementById("card").scrollIntoView({
        behavior: "smooth"
    });

});

// PRINT ID CARD

function printCard() {

    window.print();

}

// SAVE PDF

function savePDF() {

    const card = document.getElementById("card");

    if (card.style.display === "none") {
        alert("First create ID card!");
        return;
    }

    const options = {
        margin: 5,
        filename: 'Student-ID-Card.pdf',
        image: {
            type: 'jpeg',
            quality: 0.98
        },
        html2canvas: {
            scale: 2,
            useCORS: true
        },
        jsPDF: {
            unit: 'mm',
            format: 'a4',
            orientation: 'portrait'
        }
    };

    html2pdf().set(options).from(card).save();

}

</script>

</body>
</html>
