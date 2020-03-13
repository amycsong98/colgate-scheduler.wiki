backlog:
* keep track of how many time the site is visited / used
* summary page: refer to courseoff
* styling the whole app
* use a server to host the app <- firebase?
* create a security key and don't upload it on github

Good enough?
* finish off prepare innerHTML function <- good enough?
* tooltip when hovering over added courses on time-table <- is this necessary?

Version 2
* use mongodb to store data? instead of relying on api 
* share functionality?
* simple view (display only things needed (title?) vs detailed view (display all info)
* count number of credits <- need python server

current:

done:
* delete course functionality (2/8/20)
* do not allow addition of conflicting time courses (2/10/20)
* hovering a course on course-list should display the course on the time-table (2/18/20)
* a function that can guess am/pm. if the function can't guess, ask a user to choose (2/18/20): not making user choose. user can change it in settings
* change time: [hour, min, ampm] -> [hour, min] and create am pm field for a course instead (2/20/20)
* (setting): random colors chosen first for courses on the time-table. later, a user can choose.
    * random colors chosen (done) (2/14/20)
    * setting needs to be done (also be able to change am/pm) (2/20/20)
* different calendars in a single term (2/21/20)
* make hovering transparent (2/23/20)
* bug: after selecting conflicting time remove color. (2/23/20)
* header menu & print time-table function (2/23/20)
* change terms functionality & remove terms in search-form (2/9/20)
* when updating a course check against conflicting time (3/13/20)
