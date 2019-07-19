# Repo Branches
  
This repo has two branches:  
  
* `master` houses the public directory that the website is rendered from.  
* `development` contains the .Rproj file that is edited to update the website. **Use this branch when updating the website!**  
  
  
# Directory Structure  
  
The `development` branch contains the following folders:  

![development branch directory structure](https://raw.githubusercontent.com/rladies-chicago/blog/master/Add%20Events%20to%20Website/development_directory.png)

### Content  

The `content` folder contains the content that is displayed on the website. It is organized in the following manner:   
  
* **home** has files that are on the homepage.    
* **post** has `.Rmd` files and `.html` renders for each blog post on the website.  
* **project** has the content that is under the *Info* section of the website.  
* **talk** contains `.md` files for each Meetup Event we have.   
  
### Static  
  
The `static` folder contains the static content for the website. Specifically, this is where images for the website are stored.  
  
The main `img` folder contains images that are used on the website generally (e.g., the R-Ladies Logo). There are three additional subdirectories:  
  
* **events** has photos from Meetups. The file naming convention is as follows: YYYY-MM-DD-meetup ('meetup' can also be replaced by more descriptive name)  
* **exec** has head shots of exec board members for the website homepage. Files are named by using the first name of the board member. Head shots must be resized so that they are 2.6 inches in height.  
* **OLD_img** is the image archive (image files that are no longer used are moved here)  