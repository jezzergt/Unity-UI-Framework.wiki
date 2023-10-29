This manager is setup using the singleton design pattern. It can be accessed anywhere in the project with the following syntax:

`LevelManager.Instance.[method]`

Here is a list of currently supported functions:

| Methods                                  | Description |
| ---------------------------------------- | ------------------------------------------------------------------------------- |
| **LoadScene(int sceneIndex)**            | Load a scene with the passed in index (see Build Settings)                      |
| **LoadScene(string sceneName)**          | Load a scene with the passed in scene name (see Build Settings)                 |
| **LoadSceneAsync(int sceneIndex)**       | Load a scene asynchronously with the passed in index (see Build Settings)       |
| **LoadSceneAsync(string sceneName)**     | Load a scene asynchronously with the passed in scene name (see Build Settings)  |
| **LoadNextScene()**                      | Load the next scene in the build index                                          |
| **LoadPreviousScene()**                  | Load the previous scene in the build index                                      |
| **LogActiveScene()**                     | Log the currently active scene in the console                                   |

***

_For more information regarding what's accessible in UnityEngine.SceneManagment, please checkout the links below:_

_https://docs.unity3d.com/ScriptReference/SceneManagement.SceneManager.html_