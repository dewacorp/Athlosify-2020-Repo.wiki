### Reference Issue
Your project does not reference "MonoAndroid,Version=v9.0" framework. Add a reference to "MonoAndroid,Version=v9.0" in the "TargetFrameworks" property of your project file and then re-run NuGet restore.	AthlosifyMobileApp20.Android	

**Solution**

For some reason adding a MonoAndroid Version 9, add the Andorid SDK Manager and ensure Android 9.0 - Pie (Android SDK Platform 28 and Google APIs Intel x86 Atom System Image) checked.

		
