###  Pipeline Dictionary to Global Variable

pdict	is	a	hashmap	on	which	key,	object	pairs	can	be	loaded.		However,	there	are	some	built	in	pdict	keys	(variables)	that	provide	access	to	the	most	commonly	used	objects,	such	as	session	and	request.		JavaScript	controllers	can	use	alternatives	to	pdict	keys.		Here	are	some	of	them.	The	strikethroughs	indicate	implicit	packages	or	classes	in	JavaScript	controllers.


***
	
pdict	keys - Alternatives	
CurrentSession	        - session	
CurrentRequest	        - request	
CurrentCustomer	        - customer	
CurrentHttpParameterMap	- request.httpParameterMap	
CurrentPageMetaData	- request.pageMetaData
CurrentForms	        - session.forms	
		
***
