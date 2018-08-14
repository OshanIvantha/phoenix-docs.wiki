## 1. Prerequisites

You must have a URL to a valid instance of an ownCloud to test the Phoenix client.

## 2. Setup

There are two phases to setting up a testable Phoenix instance.

### ownCloud
- Follow the [official documentation](https://doc.owncloud.org/server/10.0/admin_manual/installation/system_requirements.html) to setup an instance of ownCloud.

### Pheonix
1. Clone the repository https://github.com/owncloud/phoenix to your machine.

2. Rename the **config.json.sample** within the cloned directory to **config.json** and add your ownCloud URL to the json file.
```
{
	"server" : "https://demo.owncloud.com",
	"theme": "owncloud",
	"version": "0.1.0",
	"apps" : [
                "files",
		"demo",
		"servstat"
	]
}
```
**apps** section will contain the phoenix apps that will be included with the instance. 

## 3. Build the project

Each app and the main project should be built separately. 

1. Go to each app directory in **apps/<app_name>** and install the dependancies using `npm install`.
2. Install each app using `npm run build`.
3. Install the main dependancies by executing `npm install` and build using `npm run build` while staying at the root of the project.

## 4. Run

Go to the project root and run a PHP test server using the command `PHP -S localhost:4000`.

You can test your client at, **localhost:4000**

**If you are using a local ownCloud instance (i.e Docker), you'll have to disable CORS in order to test the Phoenix client.**

### Safari

Disabling CORS is an in build functionality in Safari browser. Select,

`Develop -> Disable Cross-Origin Restrictions`

### Chrome

You will have to use an extension similar to [Allow-Control-Allow-Origin: *](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi?hl=en) in order to disable CORS.

## Login

Login using your ownCloud username and password.

![Login](https://lh3.googleusercontent.com/wcugXMX5S1NiEnxdOjPkAy6seH8E974wwXKTlU1SF7RqTuIIKCGxgtkBfGuNeuwAR9MoarV0A3p8bA=w3360-h1750-rw)