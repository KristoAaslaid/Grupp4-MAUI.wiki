# Kaamera

"Mainpage.xaml.cs" faili sai loodud funktsioon "TakePhoto". Funktsioon võtab lahti telefoni kaamera ja kui tuvastab, et on tehtud pilt, siis salvestab foto seadmesse. Enne kaamera funktsiooni kasutamist oli vaja lisada "AndroidManifest.xml" vajalikud lubad, muidu kaamera ei läinud tööle. 

# Mikrofon

Mikrofoni on praegu .NET MAUI peal keeruline tööle saada, kuna praegu puuduvad vajalikud funktsioonid selle tööle saamiseks. Katsetasime Xamarin süsteemiga mikrofoni tööle saada, aga siis tuli uueks probleemiks vananenud package'id. Teoreetiliselt on võimalik mikrofoni tööle saada .NET MAUI raamistikuga, aga see vajab päris palju vaeva.

# Kõlar - Reimo

Kuna .NET MAUI ise helifaile ei toeta siis selleks, et kasutada heli faile tuleb kasutada pluginat "Plugin.Maui.Audio". See annab võimaluse esitada heli .NET MAUI rakenduses.

# Aktseleromeeter

Hendrik ja Andrus tegelesid aktseleromeetriga. Mõlemad said selle natuke omamoodi tööle, aga kasutasid sarnaseid meetodeid. Loodi UI jaoks vajalik nupp ja siis kasutades funktsiooni väljastati aktseleromeetri andmed.