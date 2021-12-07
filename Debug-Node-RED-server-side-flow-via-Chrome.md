While tools like e.g. Microsoft VSCode offer a lot more features, it is very useful to learn how to debug Node-RED via your Chrome developer tools.  Indeed you don't need any setup, which means you can start with this very easily.

1. You need to configure ***ONCE*** the IP address of your Node-RED server, via chrome://inspect:

  ![configure](https://user-images.githubusercontent.com/14224149/145116964-5307574a-ff1c-4347-a6bd-e22a0c21929a.png)

   + Click the 'Configure' button
   + Enter `<ip address Node-RED server>:9229`
   + Click the "Done" button

   Remark: if you are running Node-RED on multiple devices, you can specify here all their IP addresses. But I wouldn't do that because - when one of the Node-RED instances is not accessible - Chrome will keep trying to access it, resulting in long waiting times...

2. Enter a debugger; statement in your function node code:

   ![Function node](https://user-images.githubusercontent.com/14224149/145117116-0937de20-0630-45ed-a953-573ca76102ba.png)

   Remark: this can also be in the code of a custom node, or a contrib node or a Node-RED standard node.  But in those cases you don't need to insert such a `debugger` statement.  Instead you can do CTRL-P at the end in the Chrome debugger (see step 7), to navigate to the .js file of the node which you want to debug (and add breakpoints on the fly)...

3. Enable your NodeJs inspector live, via this node-red-contrib-inspector node.

4. When everything went well, Chrome should see automatically that it's debugger can be attached:

   ![inspect link](https://user-images.githubusercontent.com/14224149/145117353-f7acd7ab-07bf-4f77-b4a3-53eb43ff5339.png)

   + Chrome will show your server
   + Chrome will show an "inspect" link

5. After clicking the "inspect" link, a Chrome developer console window will open. You will arrive in the debugger at your function node:

   ![debugger](https://user-images.githubusercontent.com/14224149/145117681-b98f02d3-eecf-4e91-9b1b-2c8a8da216cf.png)

   Remark: it could be that the debugger stops at another `debugger` statement of another node (e.g. another developer forgot to remove a `debugger` statement). Just use F8 to unpause the debugger and let it run to the next debugger statement (or breakpoint).

6. Now you can step through your code (via the navigation buttons on the top right), show content of variables (on the lower right), and so on...

7. It is also possible to debug other nodes, by pressing Ctrl-P, and then selecting the .js file of the node that you need to debug:

   ![find nodes](https://user-images.githubusercontent.com/14224149/145117848-8028a364-66e1-4f1a-a621-d680909957fb.png)

8. Click on a line number to add a breakpoint, where your debugger needs to stop:

   ![breakpoint](https://user-images.githubusercontent.com/14224149/145118020-405678f1-fb55-41c6-9c5b-fc7ecc49fc32.png)

Have fun!