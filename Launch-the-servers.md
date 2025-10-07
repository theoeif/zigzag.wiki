## Backend server

From the root directory, navigate to `BACKEND/zigzag` with

```bash
cd BACKEND/zigzag
```
and then launch the backend server with 
```bash
uv run manage.py runserver
```
When the server is running, you can then open the admin dashboard at <http://127.0.0.1:8000/admin/> and land on the following page 

<img width="541" height="422" alt="image" src="https://github.com/user-attachments/assets/1eab859f-a526-4be0-b0ab-dacc31053c7b" />

You can now just type-in your admin password. If you do not possess an admin user account yet, you can create it with the following command

```bash
uv run manage.py createsuperuser
```

and follow the instructions on the terminal.

> [!CAUTION]
> Do not enter personnal information on the mock database!  
> They will be accessible to everyone if you then sync it on GitHub.

## Frontend server

In another terminal, navigate to `FRONTEND/zigzag` with

```bash
cd FRONTEND/zigzag
```

and then run
```bash
npm run dev
```

When the server is running, you can type `o` then `Enter` to open the page being displayed. You will land on a page similar to this 

<img width="2234" height="1128" alt="image" src="https://github.com/user-attachments/assets/033ea7bd-ddf7-4090-98bc-a0a0a9f96731" />

Go to the menu on the left to connect with your admin account.

