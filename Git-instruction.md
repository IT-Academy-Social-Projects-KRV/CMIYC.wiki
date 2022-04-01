### Naming of branches:
1. feature_numberOfTask_ShortNameOfTask_DeveloperName 
2. bugfix_numberOfTask_ShortNameOfTask_DeveloperName  

### Card
1. Do not fix the errors when you do feature task and it not depends for your feature. Create new task for this error.
2. When you do big or important task create documentation of it (add to README.md file).
3. When card is closed as a result it should have (one of this variants):
* merged pull request  
* links
* presentation
* short conclusion at the comments for this task. 

_You mustn't close empty card._

### Desk
1. When you choose task, add yourself at Assignees 
2. When you start working with task, it must be in the column  **InProgress**.
3. When you done task, it must be in the column  **Review in Progress**
4. When Review approved card must be in the column **Reviewer approved**
5. When you finish working with task you should click on Close issue button (at the bottom of card) and your card should be in the column **Done**.

![image](https://user-images.githubusercontent.com/75213424/161327740-0dae59e2-0697-40f6-8610-c246c7c22ec7.png)

## Pull request 
### Settings 
_Settings in the right part of Pull Request._

When you create Pull Request you should add:
*   reviewers - people who should check your code (better 3)
*   assignees - yourself
*   labels - your team

![image](https://user-images.githubusercontent.com/75213424/161324525-17d8ac4d-eb64-4d27-bc4f-191ef4864b28.png)

After you created Pull Request you should add:
* projects - our project
* development - your card (issue)

![image](https://user-images.githubusercontent.com/75213424/161324775-ccf89665-cbe2-4da0-9d4c-ebe7e97dbadb.png)

### How to review
Click **Add your review**.
![image](https://user-images.githubusercontent.com/75213424/161328530-43a89d6e-0993-4d73-97ae-d8da71bbf845.png)

Firstly you should pull this branch to your local repository and run project. To copy name of branch click button with 2 rectangles.
![image](https://user-images.githubusercontent.com/75213424/161333657-15e81b23-d14b-4911-bfcd-3bbe4804de17.png)

Commands to copy and run project:
* `git checkout main `
* `git pull`
* `git checkout branch_name`
* `run project`

**Comment:**
1. To comment some string of code, you should click **+**, add your comment and **Start a Review**.
![image](https://user-images.githubusercontent.com/75213424/161328582-bedfb85c-c97b-4fe1-83f6-897670602d51.png)
2. Your comment with code will be on the main page of card, after commits. 
![image](https://user-images.githubusercontent.com/75213424/161329383-2eb0db59-a9dd-4c30-997f-83d8437539fb.png)
3. Assigner can start discussion with you and when all resolved click **Resolve conversation**.
![image](https://user-images.githubusercontent.com/75213424/161329788-ef51ee20-fce4-4098-85d0-caf707c4ffd2.png)

**Approve:**
* When all great you should click on review changes, select approve and click **Submit review**.
![image](https://user-images.githubusercontent.com/75213424/161328918-7207ddfb-4957-4602-93c4-9dfe869439ed.png)

