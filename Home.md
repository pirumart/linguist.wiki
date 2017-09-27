Welcome to the data-collection-tool wiki!
	
### Setup
- Clone this repo to your local machine
- Create a new file in the root directroy and name it `.env` 
- Copy the contents of `.env.example` to the newly created file above. 
- Run the command `php artisan key:generate` to get a new unique key
- Create a new database and name it `datagrip`. Once this is done and u've made the necessary changes to your `.env` file (if at all you need to add the database password and user) then you can run `php artisan migrate --seed` to scafold the necessary tables and create sample data to work with. 

### Programming Languages used
Laravel, Vuejs, HTML, CSS

### Contributing
1. Check out dev: `git checkout dev`
1. Update dev: `git pull`
1. Create your branch from dev (keep it lower-slug-case)
    ```bash
    $ git checkout -b [branch name]
    $ git checkout -b feature/users-profile-page-4.0.40
    ```
1. Commit periodically at safe points: 
    1. Write a micro-feature and see it working
    1. Add your changes to staging: `git add -A` or the mobis4 alias: `ga`
    1. Commit your staged changes: `git commit -m "Adds profile photo"`

### Once your Feature is Complete
When you near the completion of your feature, you'll take the typical steps to finish your feature: 
1. Run your tests, fix any issues, and commit those changes. 
1. See how many commits make up your feature: `glg`
    1. Identify how many commits are in your feature: 
    ```
    | * 3e5eabd - (4 days ago) Enforces 50 char name - Corey Sanford (hotfix/salutation)
    | * 4c2ed6d - (5 days ago) fixes permission - otim fredrick
    | * 9e64cee - (5 days ago) updates my package.json - otim fredrick
    | * 5f0922e - (6 days ago) fixes failing salutation tests - otim fredrick
    |/
    | * 1524589 - (4 days ago) Comments broken test - Jamal Alawes
    ```
    ^ In this example, there are four commits since `hotfix/salutation` was branched from dev. So you'll want to *squash* 4 commits... 
  1. Squash your commits
      1. `git rebase -i HEAD~4`
      1. Now in vim, press down-arrow to move to the second line.
      1. Press `SHIFT+V` to enter visual line mode. The second line should be highlighted now. 
      1. Press down-arrow until you reach the last commit you want to squash.
      1. Press colon `:`
      1. Enter `s/pick/s/`
      1. Press `Enter` to squash the highlighted commits upwards
      1. Type `:wq` to write & quit vim
          You should now see your squashes occurring. 
1. Update dev: `git checkout dev && git pull`
1. Rebase your branch on dev: `git checkout feature/my-feature && git rebase dev` (fix any merge conflics)
1. Run tests and resolve issues: `phpunit --stop-on-failure --stop-on-error`
1. Commit any test fixes, if they were necessary: `git add -A && git commit -am "Fixes broken tests"`
1. Push your polished branch up to GitHub: `git push`

You should see your branch on GitHub now. The CircleCI tests will run automatically. In the meantime: 
1. Click the compare button on your branch's main view page (under the **Clone & Download** button) 
1. Sift through your code and ensure it's air-tight, bullet-proof, robust, and flame-retardant. 



### Resources
- [Laravel Framework](https://laravel.com/docs/5.4)
- [Vue](https://vuejs.org)

### Features 
To be populated with time