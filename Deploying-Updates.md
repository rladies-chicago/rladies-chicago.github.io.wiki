Honestly, we do this in a super kludge-y way, so we are open to streamlining this process 😅   
  
## Update Development Branch & Preview Changes  
  
Add, save, and update files in the correct subdirectories of the `development` branch. When you are happy with these changes, do *not* knit any markdown files. Instead, preview the site locally using `blogdown::serve_site`.  This will allow you to see the updated site in the output viewer (i.e., where plots are displayed in the RStudio window). You can also expand this to view by clicking the "show in new window" button in the top left-hand corner of the output viewer.    
  
![RStudio window when previewing website](https://raw.githubusercontent.com/rladies-chicago/blog/master/Add%20Events%20to%20Website/website_update.png)  
  
When you are happy with your changes, `git add`, `git commit` (with an appropriate, descriptive commit message), and push to the `development` branch.  
  
## Updating the Master branch  
  
Once the `development` branch is updated:   
  
* Copy the `public` folder from the `development` branch and save it locally to your computer (I usually just copy to the desktop).  
* Switch to the `master` branch and copy the contents of the locally-saved `public` folder to the `master` branch (I usually allow to replace all duplicate files).  
* Add, commit, and push changes. This will allow for the website to update.   
   
