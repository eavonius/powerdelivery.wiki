1. Install [[PowerShell 3.0|http://www.microsoft.com/en-us/download/details.aspx?id=34595]] (part of WMF 3.0) if it's not already available on the build agent. 

3. Install [[chocolatey|http://chocolatey.org/]].

2. Open an administrative PowerShell console and enable all scripts (I am purchasing a certificate so you can lock down to signed scripts in the near future):
    ```powershell
    Set-ExecutionPolicy Unrestricted
    ```

4. Install powerdelivery with chocolatey from a administrative command prompt:

    ```
    cinst powerdelivery
    ```