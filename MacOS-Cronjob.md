1. Ensure that calsync is locally installed

```
$ brew install shadyabhi/tap/calsync
```

2.  Open Automator

<p align="center">
<img align="center" width="600" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/ce9c8b7e-0a11-4fc4-a3f7-5104ba4a8e69">
</p>

3. Click `File -> New` on top-left. 

<p align="center">
<img width="342" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/e5819b20-8c95-4e37-9487-4bb247557bc2">
</p>

4. Choose `Application`

<p align="center">
<img width="554" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/3840250d-8964-45a4-ad6b-a3287cba6c8f">
</p>

5. Select `Run Shell Script` on top-left after searching, double click it.

<p align="center">
<img width="401" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/949c4137-8d58-41f3-a301-c4e38a5a48d5">
</p>

6. Enter this content in the textbox. 

```
(/usr/local/bin/calsync 2>&1) >> /usr/local/var/log/calsync.log
```
<p align="center">
<img width="1026" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/7f537002-67fd-4285-a757-9e5efd800fb5">
</p>

7. On top-left, click `File -> Save`, choose location as `/Application` and name it `Calsync.app`. 

8. Open `/Application/Calsync.app`, then ensure that you choose the prompts. 

<p align="center">
<img width="400" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/da500c72-5dba-42d9-9b3d-8d5061b1e5e0">
<img width="400" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/c56cda8f-9e29-4bce-b9ce-99fbd1e95c31">
</p>

9. Setup a cron that runs every "x" minutes. Open `Terminal` and run `crontab -e`, paste the following:-

```
* * * * * open -g /Applications/Calsync.app
```

10. Voila! This will now sync your calendars every minute.