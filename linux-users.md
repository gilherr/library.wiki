# Linux Users Managment

#### Contents
- [Add New Users](#add-new-users)
- [Add User to Group](#add-user-to-group)
- [Delete Users](#delete-users)
- [Change Current User](#change-current-user)
- [References](#references)

## Add New Users

create a new user. note that its different than `useradd`.

```bash
$ adduser <username>
```

Change [create] user's password

```bash
$ passwd <username>
```

Check if user was created succesfuly

```bash
$ cat /etc/passwd | grep <username>
```

## Add User to Group

```bash
#  i.e:        sudo      gil
$ usermod -aG <group> <username>
```

## Delete Users

Use `-r` to remove the user's `Home` folder.

```bash
$ userdel -r <username>
```

## Change Current User

```bash
$ su - <username>
$ su -              # this changes to root user
```

## References

- [tecmint](https://www.tecmint.com/add-users-in-linux/)
