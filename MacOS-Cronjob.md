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
![image](https://github.com/shadyabhi/calsync/assets/631797/f334b287-6e0c-4514-9026-f600ca922378)
</p>

<p align="center">
![image](https://github.com/shadyabhi/calsync/assets/631797/ebbb0a73-4656-4241-82b1-784b2a5f311e)
</p>

9. Setup a cron that runs every "x" minutes. Open `Terminal` and run `crontab -e`, paste the following:-

```
* * * * * open -g /Applications/Calsync.app
```

10. Voila! This will now sync your calendars every minute.