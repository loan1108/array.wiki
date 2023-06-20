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

//Bài thực hành 4: 
-Tìm min
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tìm giá trị min và max của dãy </title>
</head>
<body>
    <script>
        function findMin(arr){
            var min = arr[0];
            for(let i = 0; i <arr.length; i++){
                if(arr[i]<= min){
                    min = arr[i];
                }
            }
            return min;
        }
        var nums = []; 
        for(var i = 0; i < 100; i++){
            nums[i] = Math.floor(Math.random ()* 101);
            document.write(nums[i], "<br>")

        }
        var minValue = findMin(nums);
        document.write("<br>");
        document.write("the min value is: " + minValue)
    </script>
</body>
</html>

-Tim max
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Find max</title>
</head>
<body>
    <script>
        function findMax(arr){
            let max = arr[0];
            for(let i = 0; i < arr.length; i++){
                if(max <= arr[i]){
                    max = arr[i];
                }
            }
            return max;
        }
        let nums = [];
        for(let i = 0; i < 100; i++){
            nums[i]=Math.floor(Math.random()*101);
            document.write(nums[i],"<br>");
        }
        let maxValue = findMax(nums); 
        document.write("<br>");
        document.write("Max: ", maxValue)

    </script>
</body>
</html>

//Bài thực hành 5 
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Reverse array</title>
</head>

<body>
    <script>
        function reverseArray() {
            let numbers = [-3, 5, 1, 3, 2, 10];
            // let reverse = []
            // for (let i = 0; i < numbers.length; i++) {
            //     reverse[i] = numbers[numbers.length- 1 -i];
                
            // }
            // document.write(reverse)
            let first = 0; 
            let last = numbers.length - 1; 
            while(first < last){
                let b = numbers[first]; 
                numbers[first] = numbers[last];
                numbers[last] = b;
                first++;
                last--;
            }
            document.write(numbers)
        }
        reverseArray();

    </script>
</body>

</html>

//Bai 7: Ham co san

-bai 1
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Noi chuoi</title>
</head>
<body>
    <script>
        let myColor = ["Red", "Green", "White", "Black"];
        myColor.toString();
        document.write(myColor);
    </script>
</body>
</html>

-bai 2
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Phan cach</title> 
</head>
<body>
    <script>
       let input = prompt("Input only number"); 
       let number =[]
       for(let i = 0; i < input.length; i++){
        number.push(input[i])
        if(input[i]%2==0 && input[i+1]% 2 ==0){
            number.push("-");
        }
       }
      console.log(number.join("")) 
       
    </script>
</body>
</html>

-bai 3
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Upper case</title>
</head>

<body>
    <script>
        let str = "The Quick Brown Fox";
        let upper = "ABCDEFGHIKLMNOPQRSTUVWXYZ"
        let lower = "abcdefghiklmnopqrstuvwxyz"
        let arr =[]
       for(let i = 0; i< str.length; i++){
        if(upper.indexOf(str[i]) !== -1){
            arr.push(str[i].toLowerCase());
        }else if(lower.indexOf(str[i]) !==1){
            arr.push(str[i].toUpperCase())
        }else{
            arr.push(str[i])
        }
       }
       let newStr = arr.join("")
       console.log(newStr)
    </script>
</body>

</html>

//Bai 6 caro
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Caro</title>
</head>

<body>
    <h3>Caro Game Simples</h3>
    <table id="carogame"></table>
    <input type="button" value="Change Value" onclick="changeValue()">
    <script>
        let table = document.getElementById("carogame");
        let str = "";
        let data = [];
        for (let i = 0; i < 5; i++) {
            data[i] = [0, 0, 0, 0, 0];
            for (let j = 0; j < 5; j++){
                data[i][j] = 0;
            }
        }
       
        function displayCaro() {
            for (let i = 0; i < 5; i++) {
                str += "<tr><td>"
                for (let j = 0; j < 5; j++) {
                    str += data[i][j] + "&nbsp;&nbsp;&nbsp;&nbsp"
                }
                str += "</td></tr>"

            }
            table.innerHTML = str;
        }
         displayCaro()
 
        function changeValue() {
            let positionX = +prompt("X: ");
            let positionY = +prompt("Y: ");
            data[positionX][positionY] = "X";
            displayCaro();
        }
        console.log(data)

      
    </script>
</body>

</html>
