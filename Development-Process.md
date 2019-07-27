1.  Review Jira Ticket
2.  Pull the latest of master

          * remember you will always take latest from tekventure
             *       git remote add tek https://github.com/tekventure/MEDTek_V1
          * to pull latest, 
                  git checkout master   
                  git pull tek master
3. Create a local branch based off the latest master. (branch name should be ticket number)

          *  git checkout -b MED1
4. Develop your changes
5. Create PR
          
          * add your changes, 
                        git add <filename>
          * commit your changes 
                        git commit -m "<TikectName> <a comment>"
          * push to your local branch 
                        git push origin <branchname>
          * create pr from github





