
// let studentNamesLiteral = [];


// let studentNamesObject = new Array();


// let stringArray = ["Apple", "Banana", "Cherry"];


// let numberArray = [10, 20, 30, 40];


// let booleanArray = [true, false, true, false];


// let mixedArray = ["Ali", 25, true, null, { city: "Karachi" }];



// let qualifications = ["SSC", "HSC", "BCS", "BS", "BCOM", "MS", "M. Phil.", "PhD"];

// document.write("<h2>Qualifications:</h2>");
// for (let i = 0; i < qualifications.length; i++) {
//   document.write((i + 1) + ") " + qualifications[i] + "<br>");
// }




// let students = ["Michael", "John", "Tony"];
// let scores = [320, 230, 480];
// let totalMarks = 500;

// for (let i = 0; i < students.length; i++) {
//   let percentage = (scores[i] / totalMarks) * 100;
//   document.write(
//     "Score of " + students[i] + " is " + scores[i] + ". Percentage: " + percentage + "%<br>"
//   );
// }





// let colors = ["Red", "Green", "Blue"];
// document.write("<b>Initial Colors:</b> " + colors.join(", ") + "<br><br>");


// let addStart = prompt("Enter a color to add to the beginning:");
// if (addStart) {
//   colors.unshift(addStart);
// }
// document.write("<b>a. After adding to beginning:</b> " + colors.join(", ") + "<br>");


// let addEnd = prompt("Enter a color to add to the end:");
// if (addEnd) {
//   colors.push(addEnd);
// }
// document.write("<b>b. After adding to end:</b> " + colors.join(", ") + "<br>");


// colors.unshift("Purple", "Orange");
// document.write("<b>c. After adding two colors to beginning:</b> " + colors.join(", ") + "<br>");


// colors.shift();
// document.write("<b>d. After deleting first color:</b> " + colors.join(", ") + "<br>");


// colors.pop();
// document.write("<b>e. After deleting last color:</b> " + colors.join(", ") + "<br>");


// let indexToAdd = parseInt(prompt("At which index do you want to add a color?"), 10);
// let colorToAdd = prompt("Enter the color name to add:");
// if (!isNaN(indexToAdd) && colorToAdd) {
//   colors.splice(indexToAdd, 0, colorToAdd);
// }
// document.write("<b>f. After adding at index " + indexToAdd + ":</b> " + colors.join(", ") + "<br>");


// let indexToDelete = parseInt(prompt("From which index do you want to delete color(s)?"), 10);
// let deleteCount = parseInt(prompt("How many colors do you want to delete?"), 10);
// if (!isNaN(indexToDelete) && !isNaN(deleteCount)) {
//   colors.splice(indexToDelete, deleteCount);
// }
// document.write("<b>g. After deleting " + deleteCount + " color(s) from index " + indexToDelete + ":</b> " + colors.join(", ") + "<br>");
// Question 10: Sorting Student Scores
// JavaScript
// let studentScores = [320, 230, 480, 120];
// document.write("Scores of Students: " + studentScores.join(",") + "<br>");


// let orderedScores = [...studentScores].sort(function (a, b) {
//   return a - b;
// });
// document.write("Ordered Scores of Students: " + orderedScores.join(",") + "<br>");




// let cities = ["Karachi", "Lahore", "Islamabad", "Quetta", "Peshawar"];
// let selectedCities = cities.slice(2, 4);

// document.write("<b>Cities list:</b><br>" + cities.join(",") + "<br><br>");
// document.write("<b>Selected cities list:</b><br>" + selectedCities.join(",") + "<br>");



// var arr = ["This ", " is ", " my ", " cat"];
// var singleString = arr.join("");

// document.write("<b>Array:</b><br>" + arr.join(",") + "<br><br>");
// document.write("<b>String:</b><br>" + singleString + "<br>");

