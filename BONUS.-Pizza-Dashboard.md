<p align="center">
<img width="90%" alt="screen-shot-2017-03-22-at-3 56 44-pm" src="https://user-images.githubusercontent.com/10930201/44360255-f0a5ce00-a47f-11e8-9096-32128afd9fe3.png">
</p>

Generate so much pizza data that you just have to put it in a dashboard? Really want to see how much all that <del>happiness</del> pizza is costing you? No?

Well I'm going to show you anyways. You can <em>automatically stream to an Initial State dashboard every time you order pizza</em>.

As you've probably guessed, IFTTT is going to have a part in this. This time we're using the Gmail trigger's "If new email in inbox labeled" and the Google Drive's action "Add row to spreadsheet".

Connect your accounts and enter the gmail label you used for your Pizza Hut confirmation emails. I get emails from Twitter when I receive tweets, so I created a label from the filter <strong>"total is" "pizza hut"</strong>.

Next name the spreadsheet you want rows added to - I named mine "Pizza Time". I entered <strong>{{ReceivedAt}} ||| {{BodyPlain}}</strong> as my formatted row. Save and finish the recipe. You can test it by forwarding yourself an old confirmation email.

Now head over to Google Sheets and find that spreadsheet we created (Pizza Time). You should see the time the email was sent and the body of the email in adjacent cells.

<p align="center">
<img width="60%" alt="screen-shot-2017-03-22-at-3 56 44-pm" src="https://user-images.githubusercontent.com/10930201/44359961-f5b64d80-a47e-11e8-8aeb-d8564ed7fb70.png">
</p>

Create a new sheet and enter the following formulas
<ul>
 	<li>In A1: <strong><span class=" default-formula-text-color" dir="auto">=</span><span class=" default-formula-text-color" dir="auto">IFERROR</span><span class=" default-formula-text-color" dir="auto">(</span><span dir="auto">Sheet1!A1</span><span class=" default-formula-text-color" dir="auto">)</span></strong></li>
 	<li><span class=" default-formula-text-color" dir="auto">In B1: <strong>=IFERROR(REGEXEXTRACT(<span dir="auto">Sheet1!B1</span>,<span class=" string " dir="auto">"[\$\£\€](\d+(?:\.\d{1,2})?)"</span>))</strong></span></li>
 	<li>In C1: <strong><span class=" default-formula-text-color" dir="auto">=</span><span class=" default-formula-text-color" dir="auto">IFERROR</span><span class=" default-formula-text-color" dir="auto">(</span><span class=" default-formula-text-color" dir="auto">REGEXEXTRACT</span><span class=" default-formula-text-color" dir="auto">(</span><span class=" default-formula-text-color" dir="auto">REGEXEXTRACT</span><span class=" default-formula-text-color" dir="auto">(</span><span dir="auto">Sheet1!B1</span><span class=" default-formula-text-color" dir="auto">,</span> <span class=" string " dir="auto">"ETA:.*minutes"</span><span class=" default-formula-text-color" dir="auto">)</span><span class=" default-formula-text-color" dir="auto">,</span><span class=" string " dir="auto">"([0-9]+)"</span><span class=" default-formula-text-color" dir="auto">)</span><span class=" default-formula-text-color" dir="auto">)</span></strong></li>
</ul>

You should see the following output in cells A1:C1:

<p align="center">
<img width="60%" alt="screen-shot-2017-03-22-at-3 56 44-pm" src="https://user-images.githubusercontent.com/10930201/44360053-32824480-a47f-11e8-8458-7fb6bec184ca.png">
</p>

In order to get this data into a dashboard, we are going to stream it to <a href="https://www.initialstate.com/?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pizza%20Hut%20Pie%20Tops%20-%20%5BSU%5D%20-%20Initial%20State%20webpage">Initial State</a> using <a href="https://developers.google.com/apps-script/">Google Apps Script</a>. I am not going to go over much about these, but you can <a href="https://github.com/initialstate/google-sheets-dashboard">read more in this blog post</a>. The basics are:
<ol>
 	<li><a href="https://api.init.st/auth/#/register/?client=https:%2F%2Fiot.app.initialstate.com%2Fcb%2Fauth?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pizza%20Hut%20Pie%20Tops%20-%20%5BSU%5D%20-%20Sign%20up">Create an Initial State account</a></li>
 	<li>Go to <strong>Tools</strong> -&gt; <strong>Script editor...</strong> inside of your Pizza Time Google sheet</li>
 	<li><a href="https://gist.github.com/RChloe/bde1b3d7c059c87413809917cbf58e15">Copy-paste this script</a> into the editor</li>
 	<li><a href="https://support.initialstate.com/hc/en-us/articles/360002893352-Creating-a-Data-Bucket?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pizza%20Hut%20Pie%20Tops%20-%20%5BFUS%5D%20-%20Data%20Bucket%20Support">Create a bucket inside of Initial State</a> (I named mine 🍕👟 Pie Tops and gave it the bucket key "pietops")</li>
 	<li>Put your <a href="https://support.initialstate.com/hc/en-us/articles/360002911931-Finding-an-Access-Key?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pizza%20Hut%20Pie%20Tops%20-%20%5BFUS%5D%20-%20Access%20Key%20Support">Initial State access key</a> into line 32 and your <a href="https://support.initialstate.com/hc/en-us/articles/360002911831-Finding-a-Bucket-Key?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pizza%20Hut%20Pie%20Tops%20-%20%5BFUS%5D%20-%20Buckey%20Key%20Support">bucket key</a> on line 33 if you didn't specify it in #4</li>
 	<li>Set a time-driven trigger for how often you want your Apps Script to check for updates in the spreadsheet</li>
</ol>

<p align="center">
<img width="80%" alt="screen-shot-2017-03-22-at-4 13 48-pm" src="https://user-images.githubusercontent.com/10930201/44360118-6eb5a500-a47f-11e8-83f3-a1f957bb0dea.png">
</p>

Head on over to Initial State and check out your dashboard! After a little <a href="https://support.initialstate.com/hc/en-us/articles/360002665692-Introduction-to-Tiles?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pizza%20Hut%20Pie%20Tops%20-%20%5BFUS%5D%20-%20Tiles%20Support">magicking around</a>, it might just be as 🍕-fied as mine. 😜

[<< **Step 4**: Order Pizza from your Shoes](Step-4.-Order-Pizza-from-your-Shoes)