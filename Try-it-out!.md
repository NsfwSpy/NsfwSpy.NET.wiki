# Setup NsfwSpy.App

When looking for the right solution to help you in moderating images, the first thing you want to do is test it to make sure it's up to scratch. That's why we created the [NsfwSpy.App](https://github.com/NsfwSpy/NsfwSpy.NET/tree/main/NsfwSpy.App) project, a self-hosted web application to try your own images, Gifs and videos against our image classifier.

To setup NsfwSpy.App to run on your local machine, see the steps below:

1. Check you have [Node.js](https://nodejs.org/) installed by using the following command in the terminal:
  ```
  node -v
  ```
2. Clone the git repository to your local machine.
3. Open the NsfwSpy.sln solution in Visual Studio or your preferred IDE.
4. Run the NsfwSpy.App project using IIS Express:
<img src="https://raw.githubusercontent.com/NsfwSpy/NsfwSpy.NET/main/_art/NsfwSpy.App step 3.jpg" alt="NsfwSpy App config" />

5. Upload your images and videos or paste a link to have them classified. 

<img src="https://raw.githubusercontent.com/NsfwSpy/NsfwSpy.NET/main/_art/NsfwSpy.App.gif" alt="NsfwSpy App" width="300" />

# Alternatives

If that's too much work, you can try our hosted site, that allows you to test just images at https://nsfwspy.github.io/NsfwSpy.js. This does however use our JavaScript library, [NsfwSpy.js](https://github.com/NsfwSpy/NsfwSpy.js), which usually doesn't perform as well as the .NET version, but does run fully in the browser.