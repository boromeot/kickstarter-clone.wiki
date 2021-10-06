## search

- user can use the search bar to search a project by tag or a string/substring
- upon searching redirects to a new page with search results

## Backing Projects
- If the user is logged in they can see this.
- On project page there will be a button/form.
- The user can enter an amount they want to donate. Upon submit send post request to database updating projects current funding column.


## Projects
- If you are logged in you can create a project
    - User presses a button that redirects them to a starter form (3 Page Form). After form is submitted redirects user to an edit project form page.
        - Upon submitting the 3 page form a post request is sent to create a starter project with default values. User will then be redirected to the edit project form page. Edit project form page will have many forms and each form will have put requests to specific columns of the project. 
### COMMENTS:
    - Other users will have the ability to leave comments on projects.
    - Bottom of project page will have a nav bar with a button called comments. On click of this button the comment section will appear with a button to add a comment. The button will pop up a modal form to add a comment
### UPDATES:
    - Only the owner of the project can add updates. The updates will be added to the nav bar at the bottom of the page that has a button called updates. When clicked updates are displayed.
    - When user clicks on update post. A new component will render displaying all the information of that update.
### FAQ: 
    - The user will go to a nav bar at the bottom of the screen and click on a FAQ button. The format of FAQ will have a dropdown with a question on the dropdown. When you click on the dropdown it will expand showing the answer to the question. 
    - You can have any number of FAQ’s stacked on each other.
    - Only the owner of the project can make FAQ’s