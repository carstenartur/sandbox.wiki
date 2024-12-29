A design goal is to make it easy to transfer projects to jdt.ui. For that a cleanup consists of a package structure that is similar to what you find in jdt.ui.

Here you see where the different parts of a cleanup are to be found in jdt.ui

![image](https://github.com/user-attachments/assets/40376da0-2239-4b5b-b871-fecdd474d1d5)

![image](https://github.com/user-attachments/assets/487b8733-42b0-4186-ba41-6c6cd401b604)

![image](https://github.com/user-attachments/assets/ca25eed7-694a-413d-9376-4129cf174dfb)

In the sandbox project these different packages are within one project.

![image](https://github.com/user-attachments/assets/008337e4-81d9-495d-900a-af8349e744f8)

The package "sandbox" just has to be changed to "jdt". It would be great if there was no need to change package names for such a transfer but this is not possible with jdt though technically the osgi library concept supports it.

Common plugin code is in the project "sandbox_common" and common test code in the project "sandbox_test_commons". That is a big difference to jdt.ui where you do not have this structure.

The target against the plugins are implemented you find in the project "sandbox_target".

![image](https://github.com/user-attachments/assets/75a528ba-0502-410e-b551-a1a096d95604)
