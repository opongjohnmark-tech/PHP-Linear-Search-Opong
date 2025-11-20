<?php
/*
    Linear Search checks each element of the array sequentially
    until it finds the target value or reaches the end of the array.
*/

function linearSearch($array, $target) {
    for ($i = 0; $i < count($array); $i++) {
        if ((string)$array[$i] === (string)$target) {
            return $i;
        }
    }
    return "Not found";
}

// Predefined array of at least 10 elements
$elements = [12, 45, 7, 34, 23, 9, 67, 21, 8, 55];
?>

<!DOCTYPE html>
<html>
<head>
    <title>Linear Search</title>
</head>
<body>
    <h2>Linear Search in PHP</h2>
    <form method="post">
        Enter value to search: <input type="text" name="searchValue">
        <input type="submit" value="Search">
    </form>

    <?php
    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        $searchValue = $_POST['searchValue'];
        $result = linearSearch($elements, $searchValue);

        if ($result === "Not found") {
            echo "<p>$searchValue not found.</p>";
        } else {
            echo "<p>$searchValue found at index $result.</p>";
        }
    }
    ?>
</body>
</html>