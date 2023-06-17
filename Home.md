//Bài thực hành 1
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Thao tac voi mang</title>
</head>
<body>
    <input type="text" id="input">
    <button type="button" onclick="addArr()">Add</button>
    <button type="button" onclick = "displayArr()">Display</button>
    <div id="result"></div>
    <script>
        let input;
        let result = document.getElementById("result");
        let arr = []
        function addArr(){
            input = document.getElementById("input").value;
            arr.push(input);
            console.log(arr)
            return arr;
        }
        function displayArr(){
            let e = "<hr>"
            for(let i = 0; i <= arr.length-1; i++){
                
                e += `Element ${i}:  ${arr[i]} <br>`;
                
            }
            result.innerHTML = e;
        }
        
    </script>
</body>
</html>

//Bài 2 thực hành 
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Find value in the array</title>
</head>

<body>
    <script>
        function checkValue() {
            let numbers = [-3, 5, 1, 3, 2, 10];
            let number = +prompt("check number")
            let flag = false;
            for (let i = 0; i < numbers.length; i++) {
                if (number == numbers[i]) {
                    alert(`${number} thuộc vị trí ${i} của dãy`);
                    flag = true;
                    break;
                }
            }
            if (flag == false) {
                alert(`${number} không thuộc dãy`)
            }
        }
        checkValue()

    </script>
</body>

</html>

//Bài 3 
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Find Max</title>
</head>

<body>
    <script>
        function findMax() {
            let numbers = [-3, 5, 1, 3, 3, 10];
            let max = 0;
            let index;
            for (let i = 0; i < numbers.length; i++) {
                if (numbers[i] >= max) {
                    max = numbers[i];
                    index = i;
                    

                }
            }
            alert(`Max: ${max} ở vị trí ${index}`);
        }
        findMax();
    </script>
</body>

</html>