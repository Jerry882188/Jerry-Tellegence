I HATE THIS NAME, JERRY-TELLEGENCE, BECAUSE MY FRIEND LITERALLY FORCED ME TO NAME IT THIS 


So it looks like you want to use my AI. Just to let you know, it might not be as fast, B 
I JUST CAN'T GIVE ALL OF THOSE PERKS BECAUSE IT'S GOING TO COST MONEY, SINCE MY PC + AI ACCELERATOR SETUP ALREADY COST 4699 USD

History: I should have documented this a long, long time ago because this would have been good for my college applications, but here we are.

History:
 3/23/26
 My dad bought a DGX Spark from Nvidia after much convincing. My mom wasn't so happy about me convincing my dad to get one, especially considering it's 4,699 USD

 4/12/26

 My dad is finally using it. He set up Ollama with GLM-OCR, calling the Claude Api I thought; isn't it meant for local inference?? Like, isn't the whole point of having an expensive DGX Spark to be much cheaper long-term compared to calling Nvidia endpoints, Gemini, ChatGPT, and MAI?

 5/30/26

 My dad became busy with work and no longer worked with the DGX Spark

 6/30/26

 I just learned what Nemoclaw is 

 7/10 /26

Finally, now I'm starting to build

7/21/26

Okay i setup nemoclaw + vllm +qwen 3.6 nvfp4 which is a 35-billion-parameter MoE model quantinized in nvfp4

7/30/26 

OH MY GOD MAKING A CLIENT IS SO HARD TO CONNECT. I tried to make it an HTML file and make it be able to be opened anywhere and what 

8/2/26
For some reason, it keeps giving errors, and it turns out Edge just blocks any HTTPS request a file tries to make. Yeah, kind of makes sense; imagine how suspicious a random file on your computer is trying to make an HTTPS request

8/4/26 
IT WORKS uses a client that calls an ngrok tunnel that is connected to vLLM no nemoclaw running qwen 3.6 kind of slow though

8/6/26 
How about let's use Ollama and nemotron-3 super to get the full capability of this machine out 

8/7/26 
OH MY GOD OLLAMA IS SO FREAKING ANNOYING WON'T ACCEPT NEMOTRON 3 SUPER 

8/12/26
OH MY GOD FINALLY I GOT OLLAMA RUNNING WAIT WHAT THE HELL WHY IS IT SO FREAKING SLOW turns out ollama isn't built for the DGX spark IT DOESN'T KNOW HOW TO USE it properly AND IT THINKS THAT THE VRAM AND RAM IS SPERATE UNAWARE THAT THE RAM US UNIFIED AND LITERALY COPIES IT BEFORE SENDING IT TO THE GPU RAHTER THAN DIRECTLY SENDING IT WHAT THE HELL IT LITERALY TAKES 5 MINUTES TO REPLY TO HI AND LITERALY TIMES OUT ON MATH PROBLEMS

8/13/26
NEW PLAN: USE TRT-LLM CUS AT LEAST SOMETHING KNOWS THAT THE MEMORY IS UNIFIED 

8/20/26
OH MY GOD I GOT TRT LLM AND NEMOTRON 3 SUPER RUNNING, BUT I STILL CAN'T GET THE FREAKING CLIENT TO WORK.

8/21
Oh my god, ngrok has a 1mb limit, so yeah, new plan: Cloudflare tunnel

8/29 
OHHHH MY GOD I JUST LEARNED SECURITY VULNERABILITIES WITH LOCAL MODELS. At least I'm not using Nemoclaw and Ollama, so I'm immune from that vulnerability, BUT MY TRT LLM IS EXPOSED TO THE INTERNET, but hey, I'll just use NeMo guardrails 

8/30 
I set up NeMo guardrails
BRO THIS IS SOO COMPLICATED THIS IS FIX AFTER FIX AFTER FIX AFTER FIX. I PROBABLY SHOULD HAVE STAYED WITH THE ORIGINAL ONE I LITERALLY MOVED FROM IT BECAUSE IT WAS SLOW AND NOW I'M DOWN A RABBIT HOLE, AND MY MOM WANTS ME TO FOCUS ON SCHOOL WHEN IT STARTS

11/25/26
okay thanksgiving break FINALLY FREEDOM
NAH SCREW THIS THIS IS TOO COMPLICATED LITEALY HAD TO INSTALL SO MUCH DEPENDENCIES MAKE SO MUCH CHANGES JSUT FOR EXTREMLY UNDERWHELMING RESULTS well I'm not hating on trt llm or nemotron 3 super its actually much smarter and much more powerful just that I CAN'T HANDLE IT ANYMORE I'M NOT A TEAM OF ENGINEERS AT A STARTUP IM A RANDOM HIGH SCHOOL FRESHMAN DOING STUFF OUT OF BOREDOM also it HORDS ram like 95 percent already used literally at idle it says 100 gb used out of 128 gb idle I'M REMOVING TRT LLM AND REAPLCING IT WITH THE ORIGNAL NEMOCLAW + VLLM + QWEN3.6 
Now I actually think investing in the DGX Spark was worth it; apparently, it now costs almost 7k. YAYY WE GOT IT BACK AT MSRP 

11/26 
New plan: no more ngrok or Cloudflare or custom clients. I COULD HAVE USED DISCORD FROM THE FIRST PLACE, but at least now I know 
YESSSSSSS I GOT IT LINKED OT A DISCORD BOT, AND NOW IT'S ON MY DISCORD CHANNEL. Also, no need for NeMo guardrails cus Nemoclaw got the security vulnerabilities handled. Also, I got the latest Nemoclaw + vLLM, not the old Nemoclaw + Ollama vulnerability

12/6
So yeah I'm now making the .stl file supporter cus back in the summer my friend wanted it to support .stl files because many online either suck or are behind a paywall. 

12/7 
New plan to support .stl files: I'm going to integrate a Python script that is going to convert .stl files into their exact dimensions, planes, etc and a couple of reference PNGs, and the model is going to output a script to create the new .stl files. 

new plan: with some external help now in stl file plan

Turns out reading raw stl files like my friend suggested is wildly inefficent stl files are literaly thousands of triangles and one can easily have 50K triangles which means around 1 million tokens which means with my DGX spark which literaly only has 75 tokens per second max is going to take 3 hours to read it and then 5 hours to make a resonse and by then i owuld probably get an out of memory error or session timed out and even with prompt predicting which speeds it up to max 6k tokens per second it doens't change the fact that it woudl take hours to make a response

























