## Introduction
Within cities, the possibility of multiple public service departments accessing the console is a likely scenario. With that in mind, it's important that each department have access to their resources in a secure way, without interference from malicious sources or other departments that simply shouldn't have access. The solution to this problem is role-based access on the site by user account, that allows the employee to only receive privileges to view and edit only their department's devices on the console. 

## Technologies
To accomplish this task, Smart City Console has made use of Flask session variables. From Flask's site:

>There is also a second object called session which allows you to store information specific to a user from one request to the next. This is implemented on top of cookies for you and signs the cookies cryptographically. What this means is that the user could look at the contents of your cookie but not modify it, unless they know the secret key used for signing.

## Implementation
In the database, users are assigned a username and password, along with a role corresponding to their department. When a user logs in and the database is queried, a session is created for the user to establish them as logged in. After this first session is created, a second session is created based on their credentials that grants that user permissions on the site based on their assigned role in the database. 

## Examples
Here's a basic example of login with sessions provided by Flask:
```python
from flask import Flask, session, redirect, url_for, escape, request

app = Flask(__name__)

@app.route('/')
def index():
    if 'username' in session:
        return 'Logged in as %s' % escape(session['username'])
    return 'You are not logged in'

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        session['username'] = request.form['username']
        return redirect(url_for('index'))
    return '''
        <form method="post">
            <p><input type=text name=username>
            <p><input type=submit value=Login>
        </form>
    '''

@app.route('/logout')
def logout():
    # remove the username from the session if it's there
    session.pop('username', None)
    return redirect(url_for('index'))

# set the secret key.  keep this really secret:
app.secret_key = 'A0Zr98j/3yX R~XHH!jmN]LWX/,?RT
```
Here is an excerpt of the console's login route:
```python
@app.route('/login', methods=['GET', 'POST'])
    def login():
        if 'username' in session:
            return redirect(url_for('index'))
            print 'No error'
        try:
            # Look for a form to grab a username from (this form is in the login.html file).
            # Grab the username and password and check it against the database. 
            # For the password, checked the hashed data in the database against the plaintext entered. 
            # Take the information and also create a new session that assigns permissions to the user. 
            if request.method == 'POST':
                username_form = request.form['username']
                password_form = request.form['password']
                check = DB.loginCheck(username_form, password_form)
                if check['status'] == 0:
                    session['username'] = username_form
                    # session variable for Display name
                    session['firstname'] = check['data']['firstname']
                    # session variable for role based access
                    session['roles'] = check['data']['roles']
                    # redirect to main page
                    return redirect(url_for('index'))
                # throws errors if not all fields in login are filled out
                elif check['status'] == 1:
                    flash(u'Missing Credentials', 'error')
                # throws error if invalid credentials for login
                elif check['status'] == 2:
                    flash(u'Invalid Credentials', 'error')
                elif check['status'] == -1:
                    flash(check['message'], 'error')
                else:
                    flash(u'Server error', 'error')
                
        except:
            import sys
            return "I'm broken you hurt me :(\n %s" % sys.exc_info()[1]
        return render_template('login.html')
```
Once those sessions are established, html elements can be locked or hidden based on session:
```html
<ul class="dropdown-menu dropdown-user">
{%if 'username' not in session%}
<li><a href="login"><i class="fa fa-sign-in fa-fw"></i> Login</a></li>
{% endif %}
{%if 'username' in session%}
<li><a href="logout"><i class="fa fa-sign-out fa-fw"></i> Logout</a></li>
{% endif %}
```
A user can have both read and write access to a device page, if the user does not have write access to a device, clicking is disabled from the page.
```html
<div id="permissions">
...
</div>
```
```javascript
{% if '"rainmachine":"write"' not in session['roles'] %}
window.onload=function(){
   document.getElementById('permissions').addEventListener("click", handlder, true);
   function handler(e){
      e.stopPropagation();
      e.preventDefault();
   }
}
```
## References

[Flask Sessions](http://flask.pocoo.org/docs/0.12/quickstart/#sessions)