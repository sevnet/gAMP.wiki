Random fb2k _TitleScripting Codes_ for (also random) occasional use.

Cause it takes so fuckn long for me to code anything, and when it actually works I'm so amazed that I actually kinda feel proud of myself.
Soooo yeah. Hopefully it helps someone.

## Youtube -- Insturmental ("beats") Title Parse (v0 - proof of concept) 
So sometimes I like to check out various rap insturmentals people upload on youtube; the only problem is they are titled in some whack ass promotional crap like, *[FREE FOR PERSONAL USE] FREE AristA x Arist B - TYPE DARK CRAZY ERROTIC HARDCORE TUBA JAZZY BEAT x BANGERS | "Actual Title" -- HIP/HOP RAP BEAT INSTRUMENTAL FREE SOMETAG SOMETAG SOMETAG NEW 2021 - DOWNLOAD LINK IN DESCRIPTION --- PRODUCED BY someILLITERATE* 😨 YUPPPPP THAT LOOKS ABOUT ACCURATE. ` #iWishThatWasaJoke -_- ` 
so, _anyways_, being a non-coder, with enough coding experience to know how easily certian things can be done if you actuallly know how to code, i figured this was a perfect job for a titleFormatting script. So here it is. Seems to work ~90% of the time, and in its current implementation *this will ONLY work if it's been wrapped in double quotes*, and assumes that nothing else in their long ass title has also been wrapped in these quotes, else it will prolly fuck up (tho it will likely just add Both parts, along with whateever is in between the two, as it's only really looking for the first and last double quote character in the string and parsing what's in between: 
#### theCode:
	$ifequal($strchr(%title%,"),0,%title%,$ascii($caps($substr(%TITLE%,$add($strchr(%TITLE%,"),1),$sub($strrchr(%TITLE%,"),1)))))

***

<3