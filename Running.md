To run FitNesse with Bootstrap 4 theme, `fitnesse-bootstrap-4-x.y.z.jar` must be available in the plugins 
directory or in the java classpath.

#### Warnings
1. If multiple theme plugins are available in the plugins directory (or in the classpath), another theme 
could override Bootstrap 4 theme.
2. If theme name different from `bootstrap-4` is provided via [configuration file](http://fitnesse.org/FitNesse.UserGuide.AdministeringFitNesse.ConfigurationFile) 
(or VM option `-DTheme=...`), the Bootstrap 4 them won't be loaded.

#### Standard mode
Place `fitnesse-bootstrap-4-x.y.z.jar` into plugins directory and run/restart FitNesse.

### Classpath mode
Supposing that `/path/to/fitnesse-bootstrap-4-x.y.z.jar` is the path to our theme, `/path/to/fitnesse-standalone.jar` is 
the path to FitNesse and we want to provide theme name via VM option `-DTheme=bootstrap-4`, the following command can be 
executed:

Unix-based systems
```
java -DTheme=bootstrap-4 -cp /path/to/fitnesse-bootstrap-4-x.y.z.jar:/path/to/fitnesse-standalone.jar fitnesseMain.FitNesseMain
```
Windows
```
java -DTheme=bootstrap-4 -cp /path/to/fitnesse-bootstrap-4-x.y.z.jar;/path/to/fitnesse-standalone.jar fitnesseMain.FitNesseMain
```
