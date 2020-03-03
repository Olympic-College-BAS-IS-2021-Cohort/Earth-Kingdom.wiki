Software Needed:
> mysql, jquery, foundation, CodeIgniter, aauth.
Everything but MySQL is part of the application.

How to set up the website:
> In config file of CodeIgniter, change base_url to url for the website. Everything else is relative. At least one administrator account must be in the database before deployment if using a fresh database from a script.

How to start the website:
> Deploy application and database to server. Make sure SSL is configured for security.

How to add individuals:
> Ask an administrator to have them create an account and provide them a username and email address for use. The admin will log in to the website and use the information to send a verification code to the email provided. When the soon-to-be user uses their one-time code, they can set their password on their own.

How to remove individuals:
> An admin will login into the website, go to the 'manage accounts' admin section, and remove an account and profile based on username.

How team members can update their information:
> After providing their username and email to an admin and setting up their password using a verification code, team members only need to sign in and click on 'update profile'. A form field will allow them to update their information.
