DATABASE_URL

1. [cockroachlabs.com](cockroachlabs.com)
Create an account. SignUp
Create Cluster
Copy General Connection String (replace '' with your database password)
2. [render.com](render.com)
Create an account [https://dashboard.render.com/register?next=/](https://dashboard.render.com/register?next=/)

Click New, select PostgreSQL, Enter Name and click Create Database

Copy External Database URL


3. [supabase.com](supabase.com)
Create an account and Verify it. signUp
Click new Project, Enter Name and Password (note this password)
Open the Project, Open settings, open Database, Cope "Connection string" and replace [YOUR-PASSWORD] with password from step 2
Change "Pool Mode" to Session. The replaced Connection string as DATABASE_URL
The copied URL is DATABASEURL. That You have enter as DATABASE_URL while deploying...