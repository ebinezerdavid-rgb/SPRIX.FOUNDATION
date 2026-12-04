# SPRIX.FOUNDATION
#TASK-3
<!DOCTYPE html>
<html>
<head>
    <title><b>Student Registration</b></title>

    <style>
        body {
            background-color: rgb(31, 235, 208);
            font-family: komodo;
            text-align: center;
        }

        h1 {
            color: rgb(19, 19, 39);
            font-size: 30px;
        }

        form {
            background-color: rgba(222, 245, 11, 0.575);
            padding: 25px;
            width: 350px;
            margin: auto;
            border-radius: 10px;
        }

        input {
            padding: 8px;
            margin: 5px;
        }

        button {
            background-color: rgb(38, 0, 255);
            color: rgba(255, 254, 254, 0.808);
            padding: 10px 25px;
            border: none;
            border-radius: 5px;
        }
    </style>
</head>

<body>

    <h1><b>Student Registration Form</b></h1>

    <p>Please fill in your details</p>

    <form>

        <label>Name:</label>
        <input type="text" placeholder="Enter your name">
        <br><br>

        <label>Email:</label>
        <input type="email" placeholder="Enter your email">
        <br><br>

        <label>Phone Number:</label>
        <input type="tel" placeholder="Enter phone number">
        <br><br>

        <label>Password:</label>
        
        <input type="password" placeholder="Enter password">
        <br><br>

        <label>Gender:</label>

        <input type="radio" name="gender"> Male
        <input type="radio" name="gender"> Female
        <input type="radio" name="gender"> Other

        <br><br>

        <button type="submit">Register</button>

    </form>

</body>
</html>