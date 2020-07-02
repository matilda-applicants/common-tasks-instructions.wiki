# Automatic validation for tasks

## Validation?

The beginning of the application process is a coding task that you can complete at your own pace, using the tools you normally use. We review this task in two ways:

- there are several automated tests that will run against your code to test correctness (in terms of requirements) and some other things depending on the task (like performance tests for example).
- a human will examine the code and assess things like code style, good practices, logic, etc.

Before your submission is passed to a human, we ask you to have the automated tests passed successfully.

## How do I trigger an automated validation?

It's very simple! You just need to push your code to the `master` branch of the repository we gave you access to. Github will automatically let our Continuous Integration server know and it will start running the automated tests. Note tests will run once per each time you push to `master`.

While you can push to `master` all the times you need, we ask you to treat this as you would with a real-life project. Consider a push to `master` as equivalent to a production deploy. Would you deploy any change to production without being sure enough they it works properly? No, right? So when these automated tests fail, it's like your users are suffering from a production bug you deployed! You want to avoid that on your conscience.

## How do I know if the tests passed?

You can get this information by visiting your repository on Github (`https://github.com/matilda-applicants/[your-repo-name]`).

### Make sure you switch to the `master` branch from the branches selector:

![branch selector](https://user-images.githubusercontent.com/632782/86406977-202fdf00-bc82-11ea-9b81-268b620e6a82.png)

### Look at the most recent commit on the header of the files browser

You will see either a green check ![check](https://user-images.githubusercontent.com/632782/86407119-684f0180-bc82-11ea-9537-0fa80e4acdb7.png) if the tests for that commit succeeded, a yellow dot ![dot](https://user-images.githubusercontent.com/632782/86407237-9e8c8100-bc82-11ea-98b5-77ad5cf8c198.png) if the tests are currently running, or a red X mark ![x mark](https://user-images.githubusercontent.com/632782/86407267-b06e2400-bc82-11ea-8d00-abcb1fa6f178.png) if the tests failed. Github does not automatically refresh that status, so you need to reload the Github page to see the latest. It make take a few seconds to start seeing these indicators (normally less than 10, but might be higher if there are many tests enqueued).

### Or look at the commits list for the master branch

Click on the commits list ![commits](https://user-images.githubusercontent.com/632782/86407502-2c686c00-bc83-11ea-9d35-7fd2f6acd003.png) while being on the `master` branch and you will see a list of all the commits to that branch. Each of them will show its status, so you can see which ones failed and which ones succeeded (again, Github won't refresh the status automatically, so refresh that page to see result of a yellow dot pending status).

![commits list](https://user-images.githubusercontent.com/632782/86407875-e069f700-bc83-11ea-99d4-c1cfab63e4af.png)

## Tests failed!!! How do I know what happened???!!!

Ok, first, please don't panic. You will have all the info you need to properly understand the problem (so, it's waaaay better than what you would get from your real-life users 😛 ). Remember all those checkmarks or X marks you can see on your `master` branch's commits? If you click on any of them you will see a floating infobox like this one:

![details](https://user-images.githubusercontent.com/632782/86408270-aa794280-bc84-11ea-8685-b93766aa8939.png)

Click on the "Details" link and you will be taken to the CI webpage for that build. Something like this:

![image](https://user-images.githubusercontent.com/632782/86408550-2d9a9880-bc85-11ea-9f49-b4c58b1a12b2.png)

There is a lot of information related to how the tests are built and run, so you can ignore most of the stuff except two lines that will give you what you will find useful.

To get the tests results details (which tests failed and which ones didn't) locate the following lines:

![test logs](https://user-images.githubusercontent.com/632782/86409672-57ed5580-bc87-11ea-9af2-b8e347c266e2.png)

Expand the middle line (the one starting with `docker logs`) and you'll see the tests output. For example, you will be able to see a failed test like this one:

![failed test log](https://user-images.githubusercontent.com/632782/86409766-879c5d80-bc87-11ea-902f-cb653b78999a.png)

You will also be able to see any logs that your own app outputs. Locate these lines:

![app logs](https://user-images.githubusercontent.com/632782/86409868-b3b7de80-bc87-11ea-800e-084c93ca183a.png)

Again, open the middle one (starting with `docker logs`) and you will see your app logs.

## Questions?

If you have any questions, you can reach us at candidates@matildaexp.com.