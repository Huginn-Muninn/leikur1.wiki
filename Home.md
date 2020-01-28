Welcome to the leikur1 wiki!

Myndband: https://www.youtube.com/watch?v=s4Uh-EDwRfA

Spurningar:
1. Hvað er leikjavél?
2. Útskýrðu e. GameLoop í Unity.
3. Hvað er e. asset? Nefndu algengar tegundir.
4. Hvað er e. game object og hvernig tengist það e. components í e. Inspector?
5. Hvað er líkt og ólíkt með game object og e. prefab?
6. Hvað er e. tags og e. layers?
7. Útskýrðu stuttlega hlutverk eftirfarandi glugga/svæði í Unity:
    Scene view
    Game view
    Project
    Hierarchy
    Inspector

Svör:
1.Leikjavél er hugbúnaðurinn sem veitir leikjaframleiðendum eiginleika til að smíða leiki hratt og vel.
2.Aðal þáttur hvers leiks, frá forritunarlegu sjónarmiði, er game loop. Það gerir leikinum kleift að ganga vel án tillits til inntak notanda eða skorts á því. Sérhver leikur verður og ætti að hafa game loop 
vegna þess að leikur verður að halda áfram óháð inntaki notanda.
3.Tegundir e. assets fela í sér: ljósmyndun, lógó, myndskreytingar, e. animations, hljóð- og myndmiðla, kynninga, email, vefsíður osf.
4. Gameobject er hvaða hlutur í leik sem spilarinn getur séð og / eða átt samskipti við. e. GameObjects contain (instances of) components. Every GameObject contains a Transform component. Every component can access its gameObject. Every component also get convenience accessors (properties) that retrieve the corresponding properties of its gameObject.
5. GameObjects geta haft aðra aðskilda GameObjects sem börn. Prefab er afrit af leikhlut sem breytt er í endurnýtanlega eign - hann birtist í Project möppunni og er raðgreindur sem skrá á disknum. Prefab  geta innihaldið stigveldi leikjahluta.
6.Tags are marker values that that you can use to identify objects in your Project. 
Layers are used throughout the Unity Editor as a way to create groups of objects that share particular characteristics. User Layers primarily to restrict operations such as raycasting or rendering, so that they are only applied to the relevant groups of objects.
7.
SceneView birtir 3D mynd af korti eða WebScene dæmi með því að nota WebGL

Game viewer er rendered frá  myndavélinni/unum í þínum leik. Það er fulltrúi síðasta leiksins sem birt er

Unity Folder samanstendur af tveimur möppum (og tímabundinni möppu meðan ritstjórinn er í gangi).
1) Assets: Þetta er þar sem allar lista- og kóðaeignir eru geymdar. Þú getur flutt inn eignir í þessa möppu frá Finder OSX eða Windows Explorer. Hins vegar er mjög mælt með því að nota viðmót Unity fyrir þetta verkefni.
2) Library: Nema þú ert 110% viss um hvað þú ert að gera, ættir þú ekki að reyna að bæta við, fjarlægja eða breyta innihaldi þessarar möppu þar sem það getur haft verulegar afleiðingar fyrir verkefnið þitt. Eins og getið er, ef þú flytur inn bókasafnamöppu til verkefnisins (að setja hana í eignamöppuna eða álíka) gæti það orðið til þess að Unity brýst niður.
The Hierarchy window hefur lista af öllum GameObject

The Inspector sýnir nákvæmar upplýsingar um GameObject sem þú hefur valið, þar með talið alla meðfylgjandi íhluti og eiginleika þeirra.


