My journal entries that I put in after the deadline was due. Please add these on for me or if you return them, I will paste these onto Half life!
My journal entries on Half Life might be a bit undescriptive --> If you return these and mention the journals, I can add more details!

Note: can you grant Tier 2 for me? Thx!


LIBRARY:
Journal 1 - 20/12/26 - 0.4h                  Line 15 - 48   






DATE: 20/12/26          TIME: 0.4h
Today I checked over the schematic and the PCB once again. I ran the DRC and the ERC again.

The DRC gave no issues: 
<img width="1075" height="829" alt="image" src="https://github.com/user-attachments/assets/78831e4a-f7b9-468d-97a5-38ce38c42010" />


I also went back to run the ERC:
<img width="855" height="534" alt="image" src="https://github.com/user-attachments/assets/124afcee-e361-4f05-903c-d1a1989d1316" />
Unfortunately this is a lot of errors that I need to fix!

I noticed that some of my labels were not working correctly.
<img width="331" height="547" alt="image" src="https://github.com/user-attachments/assets/9faaa4c8-3bda-4fc3-b9d9-d10f4044845f" />
To be clear, I'm pretty sure that they're working but just when I move them the points moved as well. I'm just going to delete the ends and see if it works! If it just creates more errors UNDO always exists!

As for these:
<img width="264" height="759" alt="image" src="https://github.com/user-attachments/assets/7998a0ef-d752-49a6-a088-70a446ae8268" />
I think its just empty and its supposed to be empty since I don't need them, even though they are there. I will simply put at x on them and see if that works


I went on the fix some of them of both of the above to see if that would works and for both of them it worked! So I just finished them both off!

As you can see, there are just a few more errors left

<img width="1095" height="642" alt="image" src="https://github.com/user-attachments/assets/41df34f7-aac1-4e6e-9e33-0e0fabbfba68" />

With the rest of these, I'm not sure how to deal with them, so I just left them to Gemini to ask for a solution! I'm also going to go back to half life to look at some of my old pictures of this to see some of these unconnected items were once connected and for what reason I disconnected them!

1. Some of these need a power flag - easily solved!
2. More no connect symbols!

Running ERC after fixing these gave no more errors - yay!

<img width="1009" height="669" alt="image" src="https://github.com/user-attachments/assets/d1cc8615-c487-499f-a97e-773d41bb1a62" />



DATE: 20/12/26          TIME: 1.2h
I quickly finished my BOM with a custom PCB and since its been a long time changed everything with the newest prices and checkout trolley photos needed for the submission proccess.

When I got to the PCB, I realised that it would be a LOT more expensive since it was like 100cm2 So I redid the PCB - YES! I resized everything so that it fit in something smaller. It was not very fun since a lot of them disconnected. When reconnecting the new ones I realised that this specific line had no way to go in and could not go on the back. So I had to delete another one (super hard, by the way, since PCBjam is not a good website) and change that to be a back plate. I recently switched to ZiroEDA, another online platform for my week 3 project and when you were wiring everything would light up but in PCBjam it doesn't, making this process extremely hard. I eventually did it though!

<img width="1182" height="811" alt="image" src="https://github.com/user-attachments/assets/77662df6-be2c-4471-94dc-305d811d4e8d" />

Before: 
<img width="487" height="49" alt="image" src="https://github.com/user-attachments/assets/5deb0350-b9bc-4812-9f96-58f973989316" />

Now:
UMMMM STOP!!!
BAD NEWS!!!


Running DRC gave a LOT of bad errors - gotta check them out?
<img width="1039" height="857" alt="image" src="https://github.com/user-attachments/assets/82af1daa-ee6e-478b-a4ba-040de1557cfb" />
To be honest, this doesn't look good, I might have to practicaly rewire the whole thing...

I deleted one useless line and it waved of 9 errors - I think when I moved the thing some things clashed - and these things are useless, I just need to find them and clear them!
<img width="564" height="234" alt="image" src="https://github.com/user-attachments/assets/6d900639-5d47-4f53-976f-c38e269d1b2f" />


NOTE: While I was deleting some parts, I accidently deleted some parts that I should have but technically messed up the wiring. I just rewired it.

AND... finally after deleting and rewiring and doing that like 10 times I finally finished that part and there are no errors:
<img width="1040" height="732" alt="image" src="https://github.com/user-attachments/assets/574a462c-5162-4b1a-8b6f-e142c2444040" />


Now, I'm going to get a new quote for my PCB

WOW!

I'm so happy I did that - I reduced the price by like $50

Now to add that to my BOM
<img width="1443" height="1019" alt="image" src="https://github.com/user-attachments/assets/bcdabda0-6be0-4ea1-aa5e-40299ba25250" />
I checked everything on my BOM - I changed the Pi to be bought locally since that is easier.

Now I just recorded my final reel for this project (hopefully) 

This is also not the end, a few more tasks:

Added the gerber files onto the git by exporting them

Added code on to the github repo
