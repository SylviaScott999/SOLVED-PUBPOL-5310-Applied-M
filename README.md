Download Link: https://assignmentchef.com/product/SOLVED-PUBPOL-5310-Applied-M

<p></p>
<p>
	<b><span>PUBPOL</span></b><b><span> </span></b><b><span>5310</span></b> 
</p>
<p>
	<b><span>Applied</span></b><b><span> </span></b><b><span>Multivariate Statistics</span></b> 
</p>
<p>
	<b><span>PROBLEM SET</span></b><b><span> </span></b><b><span>2</span></b> 
</p>
<p>
	<span>Fall 2025</span><b></b> 
</p>
<p>
	<b>Due</b><b> </b><b>11:55pm,</b><b> </b><b>Monday, Se</b><b>ptember</b><b> </b><b>22, </b><b><u>via Canvas</u></b>
</p>
<p>
	• &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Work&nbsp;in&nbsp;teams&nbsp;of&nbsp;2-3&nbsp;(or&nbsp;solo,&nbsp;if&nbsp;you&nbsp;strongly&nbsp;prefer).&nbsp;&nbsp;You&nbsp;can&nbsp;choose&nbsp;your&nbsp;own&nbsp;teams.&nbsp;&nbsp;Clearly&nbsp;indicate&nbsp;all the&nbsp;members&nbsp;of the team&nbsp;at the&nbsp;beginning&nbsp;of the&nbsp;problem&nbsp;set. &nbsp;Turn&nbsp;in&nbsp;one&nbsp;problem&nbsp;set&nbsp;per team&nbsp;(not one&nbsp;per&nbsp;person).
</p>
<p>
	• &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Keep&nbsp;answers&nbsp;as&nbsp;brief&nbsp;as&nbsp;possible,&nbsp;and&nbsp;include&nbsp;key&nbsp;Stata&nbsp;output&nbsp;(charts&nbsp;and&nbsp;descriptive&nbsp;statistics)&nbsp;with your answers.&nbsp;Be sure to label your charts and output clearly, and&nbsp;to indicate which question&nbsp;each chart&nbsp;is&nbsp;intended to&nbsp;answer.
</p>
<p>
	• &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Turn&nbsp;in&nbsp;the &nbsp;main&nbsp;problem&nbsp;set&nbsp;as&nbsp;one&nbsp;file&nbsp;only,&nbsp;not&nbsp;several&nbsp;documents. &nbsp;&nbsp;PDF&nbsp;preferred. &nbsp;&nbsp;Clearly&nbsp;label the&nbsp;problem set file&nbsp;(example:&nbsp;“PS&nbsp;1 –&nbsp;PADM 5310 –&nbsp;Olivero&nbsp;Miller.pdf”)
</p>
<p>
	• &nbsp;&nbsp;&nbsp;NEW:&nbsp;However, also turn&nbsp;in&nbsp;related&nbsp;.log and&nbsp;.do files&nbsp;(if&nbsp;relevant),&nbsp;as&nbsp;separate&nbsp;uploads.
</p>
<p>
	• &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Include &nbsp;relevant &nbsp;Stata &nbsp;commands &nbsp;and&nbsp;output &nbsp;(such&nbsp;as&nbsp;tables&nbsp;or&nbsp;“summarize”&nbsp;output)&nbsp;in&nbsp;your&nbsp;answers, so that we&nbsp;know what&nbsp;commands&nbsp;led to&nbsp;what&nbsp;results
</p>
<p>
	• &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;When cutting and pasting Stata results&nbsp;into your Word document, use “Courier” or “Courier&nbsp;New”&nbsp;or other fonts that&nbsp;preserve the&nbsp;neat formatting&nbsp;in Stata
</p>
<p>
	1. <b>Bivariate</b><b> </b><b>regression</b><b> </b><b>with</b><b> </b><b>cross-sectional</b><b> </b><b>d</b><b>ata.</b> 
</p>
<p>
	For this question,&nbsp;use the&nbsp;data on&nbsp;Hourly Wage&nbsp;and&nbsp;education&nbsp;of&nbsp;US&nbsp;residents&nbsp;in&nbsp;2022&nbsp;(for those
</p>
<p>
	individuals working “full time and full year”), given&nbsp;in the data&nbsp;set&nbsp;CPS-ASEC-2024_fall25.dta&nbsp;on&nbsp;the course website&nbsp;(in the&nbsp;“Data” folder).
</p>
<p>
	a. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Look at the variables.&nbsp;&nbsp;Use “summarize” for the variables&nbsp;wage,&nbsp;age,&nbsp;education,&nbsp;and&nbsp;male&nbsp;and female, and “tabulate” for education.&nbsp;&nbsp;Do the summary&nbsp;statistics&nbsp;look&nbsp;consistent&nbsp;with&nbsp;your expectations?&nbsp;&nbsp;Explain.
</p>
<p>
	b. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Run&nbsp;a&nbsp;linear&nbsp;regression of WAGE on Years of&nbsp;education&nbsp;using the “regress”&nbsp;command.
</p>
<p>
	c. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Interpret the slope&nbsp;coefficient &nbsp;–&nbsp;what&nbsp;does&nbsp;it&nbsp;tell&nbsp;us&nbsp;in&nbsp;words?&nbsp;&nbsp;Is this&nbsp;reasonable?
</p>
<p>
	d. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Interpret the&nbsp;intercept&nbsp;coefficient. &nbsp;What does&nbsp;it tell&nbsp;us&nbsp;in words?&nbsp;&nbsp;Is this&nbsp;reasonable?
</p>
<p>
	e. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Based&nbsp;on the&nbsp;regression output, what&nbsp;is the&nbsp;predicted wage for&nbsp;someone with&nbsp;12&nbsp;years&nbsp;of&nbsp;education? &nbsp;Show your work.
</p>
<p>
	2. <b>Predicting after a</b><b> </b><b>regression</b> 
</p>
<p>
	<b>a. </b>Immediately following the&nbsp;regression&nbsp;in the&nbsp;previous&nbsp;problem,&nbsp;generate&nbsp;a&nbsp;new&nbsp;variable&nbsp;that&nbsp;is&nbsp;“predicted wages”. &nbsp;You can do&nbsp;this&nbsp;in Stata&nbsp;with&nbsp;“predict&nbsp;wage_hat”&nbsp;.&nbsp;(If&nbsp;you&nbsp;want&nbsp;to&nbsp;give your&nbsp;new variable a different&nbsp;name than wage_hat, that&nbsp;is fine&nbsp;too.) &nbsp;&nbsp;Next, generate a&nbsp;new&nbsp;variable that&nbsp;is the&nbsp;residual from the&nbsp;regression. &nbsp;You can&nbsp;do this&nbsp;in Stata&nbsp;with&nbsp;“predict wage_residual ,&nbsp;resid”&nbsp;. &nbsp;(If you want to give your&nbsp;new&nbsp;variable&nbsp;a&nbsp;different&nbsp;name&nbsp;than&nbsp;wage_residual, that&nbsp;is fine too.)
</p>
<p>
	<br>
</p>
<p>
	<b>b. </b>Find someone&nbsp;in the&nbsp;dataset with&nbsp;12&nbsp;years&nbsp;of&nbsp;schooling.&nbsp;&nbsp;Confirm&nbsp;that&nbsp;their&nbsp;predicted&nbsp;wage&nbsp;is the same as your&nbsp;answer to&nbsp;the&nbsp;question&nbsp;above.
</p>
<p>
	<b>c.</b><b> </b>Confirm for a few sample cases that&nbsp;the&nbsp;residual&nbsp;is&nbsp;indeed&nbsp;equal&nbsp;to&nbsp;the&nbsp;actual&nbsp;value&nbsp;minus
</p>
<p>
	the&nbsp;predicted value. &nbsp;(Hint: &nbsp;try “list wage_per_hour wage_hat wage_residual&nbsp;in&nbsp;1/10”&nbsp;to&nbsp;get&nbsp;a&nbsp;listing of these variables for the first&nbsp;10 observations&nbsp;in the&nbsp;dataset.&nbsp;&nbsp;(You&nbsp;only&nbsp;need&nbsp;to show your calculation for one observation;&nbsp;but&nbsp;confirm for&nbsp;yourself that&nbsp;this&nbsp;is&nbsp;what&nbsp;is&nbsp;going&nbsp;on).
</p>
<p>
	d. &nbsp;&nbsp;Graphically show what&nbsp;is going&nbsp;on&nbsp;with the&nbsp;predicted&nbsp;values.&nbsp;&nbsp;You&nbsp;can&nbsp;do&nbsp;this&nbsp;with&nbsp;a&nbsp;command such&nbsp;as:
</p>
<p>
	i. &nbsp;&nbsp;graph twoway&nbsp;(line wage_hat years_education)
</p>
<p>
	ii.&nbsp;&nbsp;&nbsp;or alternatively:
</p>
<p>
	graph twoway&nbsp;(line wage_hat years_education)&nbsp;(scatter wage_per_hour years_education)
</p>
<p>
	e.&nbsp;&nbsp;&nbsp;Do the&nbsp;predicted values&nbsp;make sense? &nbsp;Do they&nbsp;look&nbsp;like&nbsp;a&nbsp;“best&nbsp;fit&nbsp;line”?&nbsp;&nbsp;It&nbsp;seems&nbsp;like&nbsp;for
</p>
<p>
	low&nbsp;educated&nbsp;individuals, the&nbsp;predictions are systematically&nbsp;strange. &nbsp;Why do you&nbsp;think that&nbsp;this&nbsp;is&nbsp;happening?
</p>
<p>
	3. <b>Creating conditional averages</b><b> </b><b>as</b><b> </b><b>a</b><b> </b><b>way</b><b> </b><b>to</b><b> </b><b>clarify</b><b> </b><b>data</b><b> </b><b>presentat</b><b>ion. </b>For this question, you&nbsp;will&nbsp;need the Stata data set&nbsp;CPS-ASEC-2024_fall25.dta, available for&nbsp;download&nbsp;in the&nbsp;“Data”&nbsp;folder on our course website.&nbsp;&nbsp;Let’s start&nbsp;with&nbsp;a&nbsp;graphical&nbsp;representation&nbsp;of&nbsp;the&nbsp;relationship&nbsp;between years of schooling&nbsp;(“years_education”) and&nbsp;wage&nbsp;(“wage_per_hour”).
</p>
<p>
	a. &nbsp;&nbsp;Create a&nbsp;scatter&nbsp;plot&nbsp;with&nbsp;wage&nbsp;on&nbsp;the Y&nbsp;axis,&nbsp;and&nbsp;years&nbsp;of&nbsp;schooling&nbsp;on&nbsp;the&nbsp;x-axis.&nbsp;&nbsp;&nbsp;This&nbsp;will&nbsp;look a&nbsp;little weird! &nbsp;Why do you&nbsp;think the&nbsp;graph&nbsp;has&nbsp;these&nbsp;vertical&nbsp;lines?
</p>
<p>
	b. &nbsp;&nbsp;It’s even&nbsp;worse than&nbsp;it&nbsp;looks.&nbsp;&nbsp;Most&nbsp;of&nbsp;the&nbsp;data&nbsp;are&nbsp;“smooshed&nbsp;together”&nbsp;down&nbsp;in&nbsp;the&nbsp;lower&nbsp;range of the wage y-axis. &nbsp;You can get&nbsp;a&nbsp;better&nbsp;sense&nbsp;of this&nbsp;by&nbsp;making&nbsp;the&nbsp;“marker&nbsp;size” <span>smaller. &nbsp;Add an option to your command “&nbsp;,&nbsp;msize(tiny)”,&nbsp;and&nbsp;show&nbsp;the&nbsp;resulting&nbsp;graph.&nbsp;This&nbsp;helps,&nbsp;but&nbsp;it’s still&nbsp;not&nbsp;clear.</span>
</p>
<p>
	c. &nbsp;&nbsp;&nbsp;Before&nbsp;proceeding further,&nbsp;use stata’s “help” command to&nbsp;look&nbsp;up the following commands: &nbsp;preserve,&nbsp;restore, collapse. &nbsp;We will&nbsp;use&nbsp;collapse to&nbsp;compute&nbsp;“conditional <span>averages”. &nbsp;But this will alter the&nbsp;data&nbsp;in&nbsp;Stata’s&nbsp;memory,&nbsp;and&nbsp;we&nbsp;will&nbsp;later&nbsp;want&nbsp;to&nbsp;return&nbsp;to the&nbsp;main data. &nbsp;The commands&nbsp;“preserve” and “restore” will&nbsp;help&nbsp;us with&nbsp;that&nbsp;part.</span>
</p>
<p>
	<span>d. &nbsp;&nbsp;Use the “collapse” command&nbsp;to&nbsp;compute&nbsp;average&nbsp;wages&nbsp;for&nbsp;each&nbsp;value&nbsp;of&nbsp;years&nbsp;of&nbsp;schooling. &nbsp;Hint: &nbsp;this will&nbsp;require&nbsp;use of the “,&nbsp;by(years_schooling)”&nbsp;option.</span>
</p>
<p>
	e. &nbsp;&nbsp;Using the “list”&nbsp;command,&nbsp;confirm that&nbsp;your&nbsp;new&nbsp;dataset&nbsp;now&nbsp;has&nbsp;only&nbsp;one&nbsp;observation&nbsp;<span>per year of schooling. &nbsp;Create a&nbsp;scatter&nbsp;plot&nbsp;on&nbsp;this&nbsp;transformed&nbsp;data.&nbsp;&nbsp;Is&nbsp;the&nbsp;relationship&nbsp;in&nbsp;this graph&nbsp;more clear, or&nbsp;less clear, than&nbsp;in&nbsp;your&nbsp;answers to&nbsp;(a)&nbsp;and&nbsp;(b)&nbsp;above?</span>
</p>
<p>
	f. &nbsp;&nbsp;&nbsp;Next,&nbsp;let’s&nbsp;return to&nbsp;our&nbsp;main data,&nbsp;and&nbsp;add&nbsp;a&nbsp;twist.&nbsp;[use&nbsp;can&nbsp;use&nbsp;“restore”&nbsp;command,&nbsp;if&nbsp;<span>you&nbsp;previously&nbsp;preserved the data.] &nbsp;Now&nbsp;(after “preserve”-ing&nbsp;again)&nbsp;collapse your&nbsp;data to&nbsp;“years of education&nbsp;by female” cells. &nbsp;You should&nbsp;end&nbsp;up&nbsp;a&nbsp;dataset&nbsp;with&nbsp;28&nbsp;observations:</span>
</p>
<p>
	<span>one for eac</span><span>h year of schooling for&nbsp;men&nbsp;(female&nbsp;==&nbsp;0)&nbsp;and for&nbsp;women&nbsp;(female&nbsp;==&nbsp;1).&nbsp;&nbsp;Create&nbsp;a scatter&nbsp;plot with two different colors,&nbsp;one&nbsp;for&nbsp;men&nbsp;and&nbsp;one for&nbsp;women.&nbsp;&nbsp;You&nbsp;can&nbsp;do&nbsp;this&nbsp;with&nbsp;a command&nbsp;like:</span>
</p>
<p>
	graph twoway&nbsp;(scatter wage year&nbsp;if female ==&nbsp;1)&nbsp;(scatter wage year&nbsp;if female&nbsp;== 0)
</p>
<p>
	<span>What do we&nbsp;learn from this graph about&nbsp;how&nbsp;wages&nbsp;vary&nbsp;across&nbsp;education&nbsp;and&nbsp;gender?&nbsp;&nbsp;How&nbsp;does the gender gap&nbsp;in wages change across&nbsp;different&nbsp;levels&nbsp;of&nbsp;education?</span>
</p>
<p>
	<span>g. &nbsp;&nbsp;What&nbsp;is the&nbsp;magnitude&nbsp;(in&nbsp;$/hour) of&nbsp;the&nbsp;gender&nbsp;wage&nbsp;gap&nbsp;for&nbsp;those&nbsp;with&nbsp;12&nbsp;years&nbsp;of&nbsp;schooling? &nbsp;For those with&nbsp;16 years&nbsp;of&nbsp;schooling?</span>
</p>
<p>
	h. &nbsp;&nbsp;Now&nbsp;restore the&nbsp;main data&nbsp;set,&nbsp;and&nbsp;then&nbsp;repeat&nbsp;part&nbsp;(d),&nbsp;except&nbsp;instead&nbsp;of&nbsp;looking&nbsp;at&nbsp;<span>“years of schooling” collapse to&nbsp;“age&nbsp;by gender” cells.&nbsp;&nbsp;Plot&nbsp;out the&nbsp;life-cycle&nbsp;pattern&nbsp;of&nbsp;wages for&nbsp;men and women. &nbsp;Is the&nbsp;gap&nbsp;consistent&nbsp;over&nbsp;all&nbsp;ages,&nbsp;or&nbsp;does&nbsp;it&nbsp;grow&nbsp;at&nbsp;certain&nbsp;parts of the&nbsp;life-cycle?</span>
</p>
<p>
	<br>
</p>
<p>
	<b>4. &nbsp;IPUMS Account creation</b><b> </b><b>and</b><b> </b><b>exploration</b> 
</p>
<p>
	The&nbsp;most&nbsp;natural&nbsp;place to go for data for your&nbsp;independent&nbsp;research&nbsp;project&nbsp;is the&nbsp;IPUMS <span>website. &nbsp;For data&nbsp;related to&nbsp;demographics&nbsp;and&nbsp;labor&nbsp;market&nbsp;outcomes&nbsp;in the&nbsp;US&nbsp;economy,&nbsp;the&nbsp;best data&nbsp;is the CPS. &nbsp;This&nbsp;is the dataset that&nbsp;the&nbsp;government&nbsp;collects&nbsp;to&nbsp;calculate&nbsp;the&nbsp;monthly&nbsp;unemployment&nbsp;rate, and to&nbsp;measure trends&nbsp;in&nbsp;poverty, etc. &nbsp;You&nbsp;can&nbsp;access the&nbsp;raw&nbsp;data&nbsp;at </span>https://cps.ipums.org/cps/. &nbsp;This&nbsp;problem&nbsp;has two&nbsp;parts.
</p>
<p>
	NOTE:&nbsp;Please&nbsp;include and&nbsp;answer for&nbsp;(a) and&nbsp;(b) for <b>each</b><b> </b><b>member</b><b> </b>of the team, <b>not </b>just one&nbsp;answer&nbsp;per team.
</p>
<p>
	a – each&nbsp;member of your team should&nbsp;request&nbsp;an&nbsp;account to&nbsp;use&nbsp;IPUMS-CPS.&nbsp;&nbsp;For this&nbsp;part&nbsp;of the&nbsp;problem set, just verify&nbsp;that this&nbsp;has taken&nbsp;place. &nbsp;(it’s&nbsp;okay&nbsp;if the&nbsp;account&nbsp;has&nbsp;not&nbsp;yet&nbsp;been&nbsp;&nbsp;approved&nbsp;by the submission deadline.)&nbsp;&nbsp;Let&nbsp;us&nbsp;know&nbsp;in the&nbsp;problem&nbsp;set with&nbsp;a&nbsp;screen&nbsp;shot&nbsp;or&nbsp;something similar that this&nbsp;has taken&nbsp;place for each&nbsp;member of the&nbsp;team.
</p>
<p>
	b –&nbsp;Each&nbsp;member of your team should&nbsp;browse the variable&nbsp;listings,&nbsp;and&nbsp;daydream/brainstorm&nbsp;what&nbsp;variables you would&nbsp;each&nbsp;like to explore. &nbsp;In&nbsp;particular,&nbsp;I’d&nbsp;like&nbsp;you&nbsp;to&nbsp;think&nbsp;of&nbsp;1-4&nbsp;“outcome <span>variables” that you would&nbsp;like to&nbsp;predict, and&nbsp;2-6&nbsp;“predictor” variables that you&nbsp;would&nbsp;like&nbsp;to&nbsp;use to&nbsp;predict them. &nbsp;You can search for variables&nbsp;(and&nbsp;see for&nbsp;what&nbsp;years/months&nbsp;those </span>variables are available) at https://cps.ipums.org/cps-action/variables/group .&nbsp;&nbsp;For this&nbsp;part of&nbsp;the&nbsp;problem, for each&nbsp;member of the team clearly&nbsp;indicate the&nbsp;“outcome”&nbsp;and&nbsp;“predictor” <span>variables you&nbsp;are&nbsp;interested&nbsp;in, and&nbsp;provide a very&nbsp;brief&nbsp;motivation for why you&nbsp;think&nbsp;it&nbsp;would&nbsp;be&nbsp;interesting to examine&nbsp;relationships&nbsp;between these variables. &nbsp;Also,&nbsp;indicate what time </span>periods and/or other sample&nbsp;restrictions that you&nbsp;would&nbsp;like to&nbsp;examine.
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com