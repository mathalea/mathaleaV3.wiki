Configuration pour tester du JS pur et mathAlea :
Le fichier de configuration du débogueur de VSCode se nomme `launch.json` et il se trouve ici `mathalea\.vscode\launch.json`.

**Attention**, pour que le débogage fonctionne correctement, il faut que le port du launch.json de VSCode soit le même que celui de webpack soit 8090.

```javascript
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [

        {   "name": "Tests JS Pure",
            "type": "node",
            "request": "launch",
            "program": "${file}", // Lance le débugger sur le fichier sur lequel on est en train de travailler

        /**
            "cwd": "${workspaceFolder}\\testsJS", // current working directory : Ça permet d'écrire directement
            // "program": "testClassPerteDuThis.js" au lieu d'être obligé d'écrire "program": "${workspaceFolder}\\testsJS\\testClassPerteDuThis.js"
            "program": "testClassPerteDuThis.js"
        */
        },
          {
            "name": "mathAlea",
            "type": "pwa-chrome",
            "request": "launch",
            "url": "http://localhost:8090/mathalea.html",
            "webRoot": "${workspaceFolder}"
        }
    ]
}
```