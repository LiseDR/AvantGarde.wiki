Produire les api nécessaire pour avoir les fonctionnalités suivantes (et aussi certains API qui ne sont pas cité ci-dessous pour pouvoir tester) 

Un user peut se connecter avec un login et un mot de passe. (/login): post Exemple : return userRepos.findByLoginAndPassword(p.getLogin(), p.getPassword()); API rend null si incorrecte et un objet user si OK 

Un user peut voir ses notes rapides (style memo). (/memo/user/{idUser}): get 

OK - Rajouter une api qui affiche tous les memos (MemoRest) 

un user peut laisser une note a l'attention d'un autre utilisateur. (/memo): post 

un user peut rajouter une notes publics (donc visible par tous). (/memo): post 

OK - rajouter la possibilité de supprimer un memo (/memo/{idMemo}) 

rajouter tous les api nécessaires pour tester tous les points 


OK - Avoir une date de création d'une notes. (/memo) : get 

OK - Un user peut rajouter des évènements (titre, description, date évent, lieu, …). (/event): post 

OK - Un user peut voir les évent a venir. (/event/after): get 

OK - Un user peut voir les évent passé. (/event/before): get 

OK - Un user peut participer à un event 

OK - Le créateur d'un event peut supprimer ou accepter des demandes de participation 


Rajoutez des notions d'ami (demande d'amis, acceptation ou refus, voir tous les amis, voir les amis de mes amis, …) 

Rajouter la possibilité d'avoir les dates d'acceptation ou de refus ; date de demande aussi 