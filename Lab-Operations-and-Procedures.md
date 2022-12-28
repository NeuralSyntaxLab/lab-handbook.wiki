
Operations and procedures in our lab are curated in two complementary ways:
* General protocols that we all share are fully described in this document as sub headings.
* Protocols that are changing per project, per user, or in time (e.g. annually), and protocols that are very technical and lengthy will be curated in the **code** section and will be briefly mentioned and linked to here.   
---
# Bird care in the lab
*Originaly created by Dr. Sanne Moorman* and slightly adapted for our operations.

As long as you have bird(s) in the lab, you are the one responsible for their care. This includes checking on your birds twice daily for general signs of good health, and making sure the birds have ad libitum access to food, water, grit, cuttle bone and the cage is clean and has a perch. Also check the temperature, humidity and lights (try to notice if the lights are on or off at a weird hour; they should be on between 14 hours/day for zebra finches and on a yearly cycle for canaries). Make sure you know how to verify that the light cycle for canaries is working properly. If the birds don't need any specific care (such as post-operative), you can ask other lab members or aviary personnel to check on your birds in the weekends and holidays. Upon your return to the lab, always double-check what they wrote when they signed off your health charts, and communicate well about when you need them to take over your bird care.

### Cage implements and food:

Each cage is provided with cuttlebone, grit and perches. The perches are positioned so the birds’ tail feathers do not rub against the cage when the bird is sitting on the perch. Perches are not to be positioned above seed or grit cups.
For all birds, water and seed (mixed tropical seeds. Different blends for finches and canaries) in unlimited supply will be provided. Seeds are replaced at least once a week. Replace cuttlebones as needed.

Water bottles: Water bottles should be filled all the way, to ensure a proper seal. Some water bottles include plastic floaters to make water level more visible.

Seed: Birds de-husk their seeds, and the husk often fall back in the seed cup. Therefore, a cup might look full to you, but there might be nothing to eat for the bird and it might starve. Therefore, once every ~1-3 days (depending on the seed cup size & number of birds in the cage) blow over the cup above a trash can to remove husks, or throw away the top ~1 cm of seeds.

### Signs of Illness:

General signs to look for are puffed-up feathers, closed eyes or eyes are pinched, lethargic, not paying attention to your presence, moving slowly (very easy to catch), keeping their beak open constantly. First things to check when you see this are air flow (cold in cage?), water bottle (sipper not clogged?), food available.

Also, always pay attention to:

* The beak: normal shape and color, clean?
* Legs/feet: distributing weight well over both feet, no discolouring or blood (if there's blood, it's usually also on the perch), leg ring is not too tight, thumb-toe is not caught in leg ring. *Note:* birds might stand on one leg and this is usually ok.
* Feces: not too wet, normal amount (no feces means obstipation, a lot is often one of the signs of diarrhoea)
* If you have any doubts: ask the vet or an experienced lab member for advice.

### Duration of housing:

In studies involving long term tracking of song development, or long term physiology recordings, the birds will be kept for periods of up to 5 months in sound-proof chambers. If your bird does not need to be in the lab, it is preferred to house it socially in the aviary.

### Health checks:

Birds need to be checked twice daily (preferably once in the morning and once in the afternoon). Sign of on a health chart with initials (not check marks).

Every room that contains birds includes a health check chart. Initials of the lab member on the health check chart indicates that a visual check of the health status of all birds in the room was made. Birds with health problems are flagged for additional attention with a “health alert” cage tag. Any behavioral indications of ongoing pain or distress results in euthanasia of the animal. Any birds showing general signs of illness will be euthanized, for the sake of the colony. The exceptions to this rule include birds that have been pecked, or physically injured in their cages and mild signs of possible diarrhea (without other general signs of illness.) Cages that are dirtied by excessively liquid droppings indicate a definite health concern, and birds will be euthanized. If any bird subjected to this treatment shows signs of deterioration in its condition, minimal improvement over 2-5 days or the possibility of being plagued by a more serious malady, they will be subjected to euthanasia. Any bird exhibiting signs of contagious disease, extreme discomfort or illness, or is afflicted by a chronic problem such as broken limbs, paralysis, as well as any birds showing signs of poor health, weakness and lethargy will be euthanized. There is a lab member on site every day, including weekends and holidays (can be a rotation student, but need to be communicated so that all birds are checked).

Euthanasia is carried only after conferring with the vet or the PI.

### Socializing Birds:

Zebra finches should be given social exposure to conspecifics by opening chamber doors 5 times weekly for a minimum of one hour each time. Canaries should be socialized in the same manner unless experiments require otherwise. Records of social exposure times should be maintained nearby each sound isolation chamber.

### Cleaning:

* Cage paper/diapers/bedding should be changed twice per week.
* Cage contents changed every month, or when visibly dirty.
* Water sippers should be sterilized weekly (serviced in aviary)
* The cage itself is washed and sterilized every 22 weeks, or as soon as it becomes visibly dirty, whichever comes first (put on dirty rack in aviary). At the time of cage sterilization, sound-proof foam (if used) should be removed, vacuumed and sprayed with quatricide and left to dry, or replaced if it is visibly dirty. The interior plastic walls of the sound chamber itself should be washed with quatricide.
If Quatricide PV is used to clean implements, staff must make sure that they are well rinsed (3 rinses), as we assume that trace amounts of Quatricide PV could be harmful to the birds.

---
# WIS computing resources

## StorWIS
StroWIS allows backing up files.
This is a slow service. It is not recommended to use it for daily activities.
Still, this is the place to keep a backup of all our data and deliverable for published work.
To connect mount `smb://isi.storwis.weizmann.ac.il`

## WEXAC
### Hardeware
The lab owns a compute node with 4 GPUs (PowerEdge R750XA Server with 2 X Intel Xeon Platinum 8358 & 4 X NVIDIA Ampere A10)
> [This open document](https://paper.dropbox.com/doc/Working-in-WAIC--BvuZ80vJqWyd3u_8zD2rBuk_Ag-ab6XDkhtm2V2zqt42ykmA#:uid=780812085531233133160523&h2) has a more complete and detailed information. It is also updated by many users. This manual manual is the place to provide some more concise or lab-specific guides for our way of working with WEXAC.
### First Connection
> ❕ In order to connect to Wexac servers, you should be connected to weizmann's inner network, either by being in the institute, or using the [VPN](https://www.weizmann.ac.il/WIT/network-services-campus-internet/remote-access/vpn).
1. Download and install [MobaXterm](https://mobaxterm.mobatek.net/download-home-edition.html)
	- This programs allow to connect to remote servers (using ssh or other protocols).
2. After installing, open it and click on the "Session" button:
![image](https://user-images.githubusercontent.com/19908942/209854676-74feed0d-2ce5-4177-9c4c-d23f2af5868e.png)
3. Choose "SSH".
4. For remote host fill `gaccess03.wexac.weizmann.ac.il`, tick the 'specify username' checkbox and specify your username.
5. Click 'OK, and your'e connected!
6. Your home folder should be created automatically under `/home/labs/yardenc/<your_username>`
### Workflow
> ❕ In order to connect to Wexac servers, you should be connected to weizmann's inner network, either by being in the institute, or using the [VPN](https://www.weizmann.ac.il/WIT/network-services-campus-internet/remote-access/vpn).

Because we have our own private server, there is no need to use LSF (the task scheduling system). Instead, we can use our server directly (like running on a normal unix machine).
It is still possible to use LSF throught the bsub command for the public queues. For guides on using it I recommend [this paper](https://paper.dropbox.com/doc/Working-in-WAIC--BvuZ80vJqWyd3u_8zD2rBuk_Ag-ab6XDkhtm2V2zqt42ykmA#:uid=587511013478669504938403&h2=Jobs-Scheduler-(LSF)).
#### IDE (writing code in the server)
It is possible to connect an IDE to the remote server and write, run and even debug from the comfort of your GUI. 
I recommend VS code. For pycharm and others - [this link](https://paper.dropbox.com/doc/Working-in-WAIC--BvuZ80vJqWyd3u_8zD2rBuk_Ag-ab6XDkhtm2V2zqt42ykmA#:uid=780812085531233133160523&h2=IDEs) is very usefull. 

### Other resources
Please check the following link for more information:
* [A collective guide of some labs](https://paper.dropbox.com/doc/Working-in-WAIC--BvuZ80vJqWyd3u_8zD2rBuk_Ag-ab6XDkhtm2V2zqt42ykmA#:uid=780812085531233133160523&h2)
* Quick references:
[http://www.weizmann.ac.il/DIS/sites/DIS/files/uploads/it/lsf_quick_reference.pdf](http://www.weizmann.ac.il/DIS/sites/DIS/files/uploads/it/lsf_quick_reference.pdf)
[https://www.weizmann.ac.il/WIT/high-performance-computing/wexac-quick-guide/general](https://www.weizmann.ac.il/WIT/high-performance-computing/wexac-quick-guide/general)
 * Wexac presentation
[http://www.weizmann.ac.il/DIS/sites/DIS/files/uploads/it/files/wexac_introduction.pdf](http://www.weizmann.ac.il/DIS/sites/DIS/files/uploads/it/files/wexac_introduction.pdf)
Also, in end of page https://appsrv.wexac.weizmann.ac.il/   that contain WEXAC Application, you have links to wexac presentation video. In the ‘timestamps’ link you have links to gpu and docker.
 * For general information, navigate our web site:  [http://www.weizmann.ac.il/hpc](http://www.weizmann.ac.il/hpc)
 * You can also join our WhatsApp channel:  [https://chat.whatsapp.com/05qVVCCcR8v9234vit28gc](https://chat.whatsapp.com/05qVVCCcR8v9234vit28gc)
 
Check the above, if you have any questions or problems send us an email to hpc@weizmann.ac.il
You also can contact:
Shlomit.afgin@weizmann.ac.il
x- 3718

---
# Online resources
* [The Open Lab Book](https://theolb.readthedocs.io/en/latest/) has many wet-lab protocols and references to their creators.