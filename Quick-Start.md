
## Quick Start
1. Download release file: [fitnesse-bootstrap-4-1.0.0.jar](https://github.com/gun88/fitnesse-bootstrap-4/releases/latest/download/fitnesse-bootstrap-4-1.0.0.jar)
2. Put `fitnesse-bootstrap-4-1.0.0.jar` in the same direcotry of `fitnesse-standalone.jar`
3. Run the command:

Unix-based systems
  ```
  java -DTheme=bootstrap-4 -cp fitnesse-bootstrap-4-1.0.0.jar:fitnesse-standalone.jar fitnesseMain.FitNesseMain
  ```

Windows
  ```
  java -DTheme=bootstrap-4 -cp fitnesse-bootstrap-4-1.0.0.jar;fitnesse-standalone.jar fitnesseMain.FitNesseMain
  ```
4. Connect to FitNesse: http://localhost/
