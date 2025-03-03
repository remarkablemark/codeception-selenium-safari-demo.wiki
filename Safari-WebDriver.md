If you're getting the error:

```
[Facebook\WebDriver\Exception\SessionNotCreatedException] Could not start a new session. Error while creating session with the driver service. Stopping driver service: Could not start a new session. Response code 500. Message: Could not create a session: You must enable the 'Allow Remote Automation' option in Safari's Develop menu to control Safari via WebDriver.
```

Then you need to enable the `Allow Remote Automation` option in Safari's Develop menu to control Safari via WebDriver.

Open Safari and click on **Settings...**:

![Settings](https://github.com/user-attachments/assets/18e714dd-facf-4e77-a047-4a40fff1bb55)

Navigate to the **Developer** tab and check **Allow remote automation**:

![Developer](https://github.com/user-attachments/assets/b51ed723-78d7-44d1-b627-f4a916ecca09)
