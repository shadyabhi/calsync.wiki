# Web on Google Cloud

1. Login to console.cloud.google.com

2. Visit with the right logged-in user 

`https://console.cloud.google.com/getting-started?authuser=2`

3. Create new project or use existing project. 

`https://console.cloud.google.com/projectcreate?authuser=2`

<p align="center">
<img width="594" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/1bcdca68-0978-494d-bcb3-daa2a1a28de5">
</p>

<p align="center">
<img width="1918" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/2e504f40-1f05-4eae-b0fa-18e60d27d4b2">
</p>

4. Navigate to "Google Calendar API" page and "Enable it"

* Search "google calendar api" and choose "Google Calendar API" 

<p align="center">
<img width="1201" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/8b341154-4038-4a0d-9df9-5494fa0577eb">
</p>

5 Enable Google Calendar API.

<p align="center">
<img width="759" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/5cf4d5db-4c8a-4cad-93ec-290b9092ce28">
</p>

6. Create credentials.json

* Create Oauth Application

<p align="center">
<img width="1910" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/3f5a1a4d-8767-4573-8d07-9e35e0fb068c">
</p>

* Configure OAuth Consent Screen
    * Choose `External`
    * Add your email ID as "Testing users", otherwise you'll get the "App unverified error" while getting the token.
    * For scopes, leave everything empty.

<img width="847" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/30031667-9460-4514-96da-227ee24e599a">

7. Create oauth client

<p align="center">
<img width="866" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/2385740a-9bbe-4c6a-96d9-7d834dc91960">
</p>

Download JSON, rename it to `credentials.json` and move to `~/.config/calsync/credentials.json`.

<p align="center">
<img width="986" alt="image" src="https://github.com/shadyabhi/calsync/assets/631797/d7fff0cc-5862-4505-a670-670167983deb">
</p>



# CLI way

- Install gcloud cli:- 

```bash
➤ brew install --cask google-cloud-sdk
```

- Login, create new project:- 

```bash
➤ gcloud init
```

- Create new project, make sure its unique, I added my suffix to make sure its unique.

```
➤ gcloud projects create calsync-shadyabhi
```

- Select project

```
➤ gcloud config set project calsync-shadyabhi
Updated property [core/project].
```

- Enable Google Calendar

```
➤ gcloud services enable calendar-json.googleapis.com
Operation "operations/acat.p2-582178116564-5d220b48-62d8-493b-b547-eef961491467" finished successfully.
```

- Create service account, provide right permissions. 

```
➤ gcloud iam service-accounts create calsync-sa
Created service account [calsync-sa].

➤ gcloud projects add-iam-policy-binding calsync-shadyabhi --member="serviceAccount:calsync-sa@calsync-shadyabhi.iam.gserviceaccount.com" --role="roles/owner"
```






