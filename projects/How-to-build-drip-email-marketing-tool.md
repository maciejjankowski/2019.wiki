* Take one of chart building tools out there
  * [chartmage](http://chartmage.com/)
  * [rete](https://github.com/retejs/rete/)
  * [visjs](https://visjs.org/showcase/index.html)
  * [state.js](http://statejs.org/)
  * [bpmn.io](https://demo.bpmn.io/new)
  * [mermaid.js](https://mermaidjs.github.io/demos.html)
  * [modelling languages 1](https://modeling-languages.com/javascript-drawing-libraries-diagrams/)
  * [modelling languages 2](https://modeling-languages.com/chart-mage-uml-sequence-diagrams-textual-autocomplete/)
* connect [sendgrid](https://sendgrid.com/) or [other email API](https://easysendy.com/blog/most-reliable-mandrill-alternative-smtp-relays/)
* Markdown editor [showdown](https://github.com/showdownjs/showdown) or [markdown alternatives](https://www.slant.co/options/1903/alternatives/~markdown-alternatives)
* [firebase as backend](https://firebase.io)
  * []()
* RODO - free - storing clients emails in localstorage or alternative, hashed emails used for tracking

### self hosted contenders
* [comparison](https://geekflare.com/self-hosted-marketing-email/)
* [drip mautic](https://www.marketingautomationinsider.com/drip-vs-mautic/)
* [nuevomailer](https://www.nuevomailer.com/email-auto-responders)
* [mailtrain](https://mailtrain.org/)


````chartmage
((Sign up)) ->> Send 1st line of Code
subgraph 1st line
	Send 1st line of Code ->> Read 1st line of Code?
	Read 1st line of Code? - No ->> Nudge 1st line of Code
	Nudge 1st line of Code ->> Read Nudge 1st line of Code?
end
	Read Nudge 1st line of Code? - No ->> Send Exit Survey

subgraph VS CODE
	Read Nudge 1st line of Code? - Yes ->> Send VS Code
	Read 1st line of Code? - Yes ->> Send VS Code
	Send VS Code ->> Read VS Code?
	Read VS Code? - No ->> Nudge Need help w/ VS Code
		Nudge Need help w/ VS Code ->> Read Nudge VS Code?
end
	Read Nudge VS Code? - No ->> Send Exit Survey
subgraph Kata 1
	Read Nudge VS Code? - Yes ->> Send Kata 1
	Read VS Code? - Yes ->> Send Kata 1
		Send Kata 1 ->> Read Kata 1?
			Read Kata 1? - No ->> Nudge Kata 1 
		Nudge Kata 1  ->> Read Nudge Kata 1?	
end
Read Nudge Kata 1? - No ->> Send Exit Survey

subgraph Kata 1
	Read Nudge Kata 1? - Yes ->> Send Kata 2	
	Read Kata 1? - Yes ->> Send Kata 2
		Send Kata 2 ->> Read Kata 2?
			Read Kata 2? - No ->> Nudge Kata 2
				Nudge Kata 2 ->> Read Nudge Kata 2?
end


		Read Nudge Kata 2? - Yes ->> ((Send Thank You))
		Read Kata 2? - Yes ->> ((Send Thank You))
		Read Nudge Kata 2? - No ->> Send Exit Survey
````