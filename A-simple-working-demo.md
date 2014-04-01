```python
    from flask import Flask, flash, redirect, url_for, request, get_flashed_messages
    from flask.ext.login import LoginManager, UserMixin, current_user, login_user, logout_user

    app = Flask(__name__)
    app.config['SECRET_KEY'] = '123456790'

    login_manager = LoginManager()
    login_manager.init_app(app)


    from flask.ext.login import UserMixin
    class UserNotFoundError(Exception):
        pass


    class User(UserMixin):
        '''Simple User class'''
        USERS = {
            # username: password
            'john': 'love mary',
            'mary': 'love peter'
        }
        
        def __init__(self, id):
            if not id in self.USERS:
                raise UserNotFoundError()
            self.id = id
            self.password = self.USERS[id]
        
        @classmethod
        def get(self_class, id):
            '''Return user instance of id, return None if not exist'''
            try:
                return self_class(id)
            except UserNotFoundError:
                return None

                
    @login_manager.user_loader
    def load_user(userid):
        return User.get(userid)


    @app.route('/')
    def index():
        return (
            '''
                <p>{0}</p>
                <h1>Hello {1}</h1>
                <p>{2}</p>
            '''.format(
                ', '.join([str(m) for m in get_flashed_messages()]) or '',
                current_user.get_id() or 'Guest',
                ('<a href="/logout">Logout</a>' if current_user.is_authenticated()
                    else '<a href="/login">Login</a>')
            )
        )


    @app.route('/login')
    def login():
        return '''
            <form action="/login/check" method="post">
                <p>Username: <input name="username" type="text"></p>
                <p>Password: <input name="password" type="password"></p>
                <input type="submit">
            </form>
        '''


    @app.route('/login/check', methods=['post'])
    def login_check():
        # validate username and password
        user = User.get(request.form['username'])
        if (user and user.password == request.form['password']):
            login_user(user)
        else:
            flash('Username or password incorrect')
        
        return redirect(url_for('index'))

        
    @app.route('/logout')
    def logout():
        logout_user()
        return redirect(url_for('index'))


    if __name__ == '__main__':
        app.run(debug = True)
```