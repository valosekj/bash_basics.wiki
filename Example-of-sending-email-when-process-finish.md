Illustrative code how to send email from CLI when process finish:

```console
sleep 5; create_email sleep somebody@somewhere.com; send_email_when_finish.sh send_now dummy_email_sleep.txt
```

- `create_email` creates dummy email with filename including process name, in this case `dummy_email_sleep.txt`

- `send_email_when_finish.sh` sends email (recipient's email address(es) is included in `dummy_email_sleep.txt`)

Similar construction can be created also inside a script.
