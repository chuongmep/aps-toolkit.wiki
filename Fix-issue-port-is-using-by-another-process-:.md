1Check and Kill the Process Using the Port: Identify and terminate the process that is using the port.

On macOS or Linux, you can use the following commands:

```bash
lsof -i :8080
```
This command will list the process using port 8080. Note the PID (Process ID) and then kill it:

```
kill -9 <PID>
```