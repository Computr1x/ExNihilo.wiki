# Nuget package  
Package descriptions you can find on this link [[link](https://www.nuget.org/packages/ExNihilo/)]  
1. Select Project > Manage NuGet Packages.
2. In the NuGet Package Manager page, choose nuget.org as the Package source.
3. From the Browse tab, search for ExNihilo, select ExNihilo in the list, check include prerelease checkbox and then select Install.
![image](https://user-images.githubusercontent.com/44768267/198897982-9265cf97-202c-49d8-b6ec-7da97a9509ec.png)
4. If you're prompted to verify the installation, select OK.


# Import dll  
Available dll's version you can find on [realeases page](https://github.com/Computr1x/ExNihilo/releases).


Initially, the new console app project doesn't have access to the class library. To allow it to call methods in the class library, create a project reference to the class library project.

1. In Solution Explorer, right-click the ShowCase project's Dependencies node, and select Add Project Reference.  
![image](https://user-images.githubusercontent.com/44768267/198894389-abf1057a-5b13-46da-836e-1b1a26c5a00d.png)
2. In the Reference Manager dialog, select the ExNihilo dll, and select OK.
![image](https://user-images.githubusercontent.com/44768267/198894486-ecee7aa7-14d9-4c2e-8ff2-5db2ba70c57a.png)
