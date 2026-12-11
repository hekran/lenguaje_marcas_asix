1. ¿Cuántas veces has escrito clases de breakpoint en el paso 1 y cuántas en el paso 2?
6 veces

2. ¿Qué ventaja tiene row-cols si la lista tiene 30 elementos en vez de 6?
Que no tienes que escribir las clases 30 veces, si son iguales con 1 vez basta.

3. En la versión con row-cols, pon col-12 en una sola columna. ¿Qué ocurre y por qué?
No veo que ocurra nada, entiendo que deberia ocupar todo el ancho, talvez no lo haga por especificidad, porque pese menos o algo asi. 
Lo he buscado y si debe ser por eso, he probado con w-100 que debe tener mayor especificidad en lugar de col-12 y si ocupa todo el ancho y el resto de divs saltan a la siguiente linea.

4. ¿En qué caso es mejor usar col-* en cada columna? Pon un ejemplo.
Si los elementos no ocupan todos lo mismo sino que son diferentes anchos, ahi si habría que usar col-* en cada elemento. Por lo que veo podría usarse de forma específica en alguno dentro de un row-cols, aunque teniendo en cuenta la especificidad.