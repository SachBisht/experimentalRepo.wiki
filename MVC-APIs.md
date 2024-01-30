## Prerequisites:

* Laptop
* VS with Dot Net Framework, C#, Web Dev tools installed
* Existing Web project (Cos that's the point of this tutorial, if you want an independent API project, DO NOT PROCEED WITH THIS TUTORIAL)

## Steps to Create a Web API Controller for your MVC Application

In order to create and register a Web API Controller, follow below simple steps for your MVC web app:

* Right click on your controllers folder, and click Add -> Controller.

![image](https://github.com/SachBisht/experimentalRepo/assets/38837385/7043a757-eeba-454f-ae69-20d28a677258)

* A pop-up opens, select your Controller API with actions (for easier initial verification of your API actions).

![image](https://github.com/SachBisht/experimentalRepo/assets/38837385/b99cb279-507e-48e5-a214-2fafde6a3324)

* Give a proper name to your API controller.
* The new API Controller class file contents should look something like this:

![image](https://github.com/SachBisht/experimentalRepo/assets/38837385/ba10cd98-05ae-4475-89d5-79280c6f7a64)

* Check if all the inclusions are correct in your file:

![image](https://github.com/SachBisht/experimentalRepo/assets/38837385/a6f7722a-0fba-4edd-bbd2-d6f5d7e0c0f0)

* Next, check App_Data folder, it should contain the `WebApiConfig.cs` file, with contents as below:

![image](https://github.com/SachBisht/experimentalRepo/assets/38837385/b6a1ce25-7dd4-4192-a58f-f36db4f4811a)

* Now, the final nail in the coffin, is to register your `WebAPIConfig` in the `Global.asax.cs` file:

![image](https://github.com/SachBisht/experimentalRepo/assets/38837385/b54639d5-a33d-4de1-824a-4a1ccc7e930c)

* Run the web project and put the `{ApplicationBaseURL}/api/{APIControllerName}` URL in the browser, which will return output something like this:

![image](https://github.com/SachBisht/experimentalRepo/assets/38837385/0d34633f-3293-48fe-886a-8823f7c2865e)

* This is what your current `Get` method, in your newly created API controller, returns.

**Voila, A basic API is now integrated in your Web Application.**

Play with the API controller, add different return types, strings, files, arrays, JSONs, integrate logging, change action methods to do various tasks, add Middlewares as per your requirements and for God's sake, KEEP CODING!