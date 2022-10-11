Produire les api nécessaire pour avoir les fonctionnalités suivantes (et aussi certains API qui ne sont pas cité ci-dessous pour pouvoir tester) 

Un user peut se connecter avec un login et un mot de passe. (/login): post Exemple : return userRepos.findByLoginAndPassword(p.getLogin(), p.getPassword()); API rend null si incorrecte et un objet user si OK 

Un user peut voir ses notes rapides (style memo). (/memo/user/{idUser}): get 

Rajouter une api qui affiche tous les memos (MemoRest) 

un user peut laisser une note a l'attention d'un autre utilisateur. (/memo): post 

un user peut rajouter une notes publics (donc visible par tous). (/memo): post 

rajouter la possibilité de supprimer un memo (/memo/{idMemo}) 

rajouter tous les api nécessaires pour tester tous les points 