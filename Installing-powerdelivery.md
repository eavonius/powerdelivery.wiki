1. Install [[PowerShell 3.0|http://www.microsoft.com/en-us/download/details.aspx?id=34595]] (part of WMF 3.0) if it's not already available on the build agent. 

3. Install [[chocolatey|http://chocolatey.org/]].

2. Open an administrative PowerShell module and enable signed scripts:
    ```powershell
    Set-ExecutionPolicy RemoteSigned
    ```

4. Install powerdelivery with chocolatey from a administrative command prompt:

    ```
    cinst powerdelivery
    ```