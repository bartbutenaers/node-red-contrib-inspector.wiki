From time to time something takes much more time as expected.  In the following tutorial we will analyze why deploying a Node-RED flow suddenly became very slow.

1. You need to configure ***ONCE*** the IP address of your Node-RED server, via chrome://inspect:

   ![configure](https://user-images.githubusercontent.com/14224149/145116964-5307574a-ff1c-4347-a6bd-e22a0c21929a.png)

   + Click the 'Configure' button
   + Enter `<ip address Node-RED server>:9229`
   + Click the "Done" button

   Remark: if you are running Node-RED on multiple devices, you can specify here all their IP addresses. But I wouldn't do that because - when one of the Node-RED instances is not accessible - Chrome will keep trying to access it, resulting in long waiting times...

2. Enable your NodeJs inspector live, via this node-red-contrib-inspector node.

3. When everything went well, Chrome should see automatically that it's debugger can be attached:

   ![inspect link](https://user-images.githubusercontent.com/14224149/145117353-f7acd7ab-07bf-4f77-b4a3-53eb43ff5339.png)

   + Chrome will show your server
   + Chrome will show an "inspect" link

4. After clicking the "inspect" link, a Chrome developer console window will open. 

5. Go to the ***"Profiler"*** tabsheet and start a new CPU profile, to record which kind of processing Node-RED is doing at the moment:

   ![image](https://user-images.githubusercontent.com/14224149/202930997-14228878-18b7-4b8b-a3a4-9e666b07a5e3.png)

   ***CAUTION***: make sure all your other actions in Node-RED are completed when you start the profile.  Because otherwise you will also record CPU information about those other actions, which makes the result hard to interpret correctly!

6. Now execute the action in Node-RED which takes long.  In this case, click the Deploy button.

7. As soon as the slow action is completed, stop the profile in the "Profiler" tabsheet again (via the ***"Stop"*** button).

8. Now the ***flame chart*** will automatically be displayed. 

   ![image](https://user-images.githubusercontent.com/14224149/202931344-9e3c4a68-18e3-429a-b6b0-98637bd723dd.png)

9. Zoom in on the time interval of interest (most probably where the highest peaks are), by dragging with the mouse.  That way you will see much more details:

   ![image](https://user-images.githubusercontent.com/14224149/202931381-d64b4231-474b-4eb9-9f9a-1256b340087c.png)

   The horizontal bars represent a function call.  The length of the bar corresponds to the CPU time consumed by that function.  Which means that we need to look for ***long bars***, because there we have spend most of the (CPU time).

   Those functions can call in turn one or more other functions.  This is represented by the bars below a bar.  So by searching down vertically, you can determine in more detail which (sub)functions have consumed most time.  But still you need to keep searching for the longest bars.
