# Front end implementation of live chat module

Because you're likely going to need fine tuning of the behavior of the chat module, a good chunk of the behavior sits on your code base. Here's a nice starting point: a web page that will select a random user who's activated themselves as being available for chat in the CMS. 

You can download the CSS, JavaScript, and PHP here: https://gist.github.com/torleif/d93fa7b6f938d25dcfb2

Note we ran into issues with our CDN with this module. I recommend modifying the javascript to include a random number when polling the server

First the user will enter their name
![livechat1](https://cloud.githubusercontent.com/assets/67215/13973128/7e45a546-f104-11e5-8ab6-5f141f5947e7.PNG)
Then the site will select a person who is available for chat randomly
![livechat2](https://cloud.githubusercontent.com/assets/67215/13973129/7e69b8f0-f104-11e5-810a-a1bfd23deb5c.PNG)
Then the two users can chat
![livechat3](https://cloud.githubusercontent.com/assets/67215/13973130/7e864b46-f104-11e5-94ca-495c81b3e3e9.PNG)
