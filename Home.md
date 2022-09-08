# Blog
HD Versions Videos whose gifs were used can be found on [Playlist](https://www.youtube.com/playlist?list=PLjpbm8yWbSjMlHu2BynX2lXg3tEzGbW8q)  

***

I started by making a function that identifies Elderflame's Blue and it worked close enough, then wherever a pixel satisfied the blue function, the program shifted it hues, converting this  
![Elderflame Blue](https://user-images.githubusercontent.com/99952983/154852521-af93f5db-2711-4747-b888-1cd70af27065.gif)  
to this  
![Elderflame Green](https://user-images.githubusercontent.com/99952983/154852681-7a37f5e8-a4ac-4b6e-9d56-e071538a906c.gif) 

This worked fine, but it did some more edits in each frames. You can see that some parts on the ground are being painted green as well and the function ran over all 1920x1080 pixels for each frame which led to each frame taking about 5 seconds in this particular input.  
To combat this, I made a mask.png file, which is a b/w picture which indicates which part of the frames needs to run the function. This made the program faster (function runs on less pixels) and colored less of the background.  
But how do I make an effective mask?    

I went down in a map with cheats on, and fired the gun I wanted to make the mask of, seeing that Ion has no variants, I went with the Ion Sheriff.  
![Ion Mask 1](https://user-images.githubusercontent.com/99952983/154853269-a24f9e55-8ed7-46c8-8542-9d4ff01654e6.gif)  
I then made a function for Ion's Blue similar to Elderflame's Blue, and marked whatever pixel ever had an Ion-Blue  
![Ion Mask 2](https://user-images.githubusercontent.com/99952983/154853352-ba466374-1d19-4bc2-96d7-0a17f3ef63ed.gif)

I cleaned up the last frame of this mask (removed the player's hand model and some extra bits), and using this mask tried to edit a clip where I used the Ion Sheriff.  

![Ion Blue](https://user-images.githubusercontent.com/99952983/154853631-1059c68b-6dbc-4ae8-ac01-3f3f6090a19a.gif) to  ![Ion Green](https://user-images.githubusercontent.com/99952983/154853698-2772e920-321d-40db-a708-2118a4c45272.gif)

This worked like a charm, so I ran some tests for the Pink BlastX Phantom to identify each color
![pink blastx test](https://user-images.githubusercontent.com/99952983/154854026-c30e617a-2a47-4bad-b05e-5444bc3af23d.png)  
Using this new function for blastx, I made these:  
![Pink BlastX Basic](https://user-images.githubusercontent.com/99952983/154854142-9ff86f57-b317-4f49-824b-c571e162c8a5.gif) ![Pink BlastX Zedd](https://user-images.githubusercontent.com/99952983/154854143-83b52720-a549-4828-9efd-dcd24e1907af.gif) (Xedd Phantom ^_^)  
![Pink BlastX DM](https://user-images.githubusercontent.com/99952983/154854386-bef47a43-2080-4b74-928f-e66eb12d42ff.gif) ![Pink BlastX to Yellow](https://user-images.githubusercontent.com/99952983/154854399-8223cf3e-2f28-4148-8293-378b55c7e795.gif)  

The current version works on,
BlastX Pink
Ion Blue
Prime 1 Yellow
Gaia Red
Elderflame Black
and Protocol Pink 




