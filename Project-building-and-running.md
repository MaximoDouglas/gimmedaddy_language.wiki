# Build
### 1. In eclipse, right click on the gimmeDaddy project -> Run as -> Maven install.
![](https://lh6.googleusercontent.com/y_iVOarnU4u14OZcliG4UdaiZpai2D31_ExfkuUUHVtudCLaOHb3Yxo7JFxBT_1M_U5QxW8H2BxsOhJDeoqb=w1366-h637-rw)

### 2. If the build run successfully, you will see the BUILD SUCCESS in the console
![](https://lh4.googleusercontent.com/jiJ-Us6HiEeOgxfLN_QgBU-a4ViAskZOswEVzdrMEb9FYglsbNgc0sT_KRZF2fuosJ-iGh39HzU1ZG_y4ZES=w1366-h637-rw)


# Running
### 3. Go to the project folder -> target. You will see a .jar file. This jar is the result of the build you made.
![](https://lh3.googleusercontent.com/ASiAmuPz6z_J8Uv9bU_HO0jNt19xNw0-wy6OmpiyH9V4TcZYbsQBx8Kt4lsHA6jt2BEbzZXekT0WxcVtgBtc=w1366-h637-rw)

### 4. To run the analysis, you need some file to analyze. Create a file. In the example, it's called OlaMundo, and write the code you want to analyze.
![](https://lh6.googleusercontent.com/2ts-VMiy9aLaSkgnqWnR-neef3NCHzW1d1-8itrw7V-TjxVLEugQdICANLMmHpuz0fwnl_oAyBUvu9kjRilb=w1366-h637-rw)

### 5. Open a terminal. In the example is the Windows cmd. Navigate to the folder containing the .jar file and the code file and run the command: `java -jar <jarName>.jar <fileName>`. In the example is: `java -jar compilador-0.0.1-SNAPSHOT.jar OlaMundo`
![](https://lh4.googleusercontent.com/bI__ymJ4Jc8bRs5oRZ6peRNTyCai7sRa4bAUckmOZQVYAlrvqjxqQKh5DTWeIQpmB3RR_iQpQZFoaLZmYyAg=w1366-h637-rw)

### 6. If everything is ok, you will see some token of your file (if its not an empty file) in the pattern of a token especified in the [Requiriments doc](https://docs.google.com/document/d/1qwUakbFN4z-DbqF-ii1QtcFGXKE5oivdp3YfMdJbCcQ/)
![](https://lh4.googleusercontent.com/z5UCJrPKplSfe3KR5TZfRthAQHlSFRztDLWTB6eoiZut1x8j6soYp9Yzsk9q3oLplIEuHKgMrX5fs_0QBBpp=w1366-h637-rw)