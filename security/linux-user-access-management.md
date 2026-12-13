# Lab 02 – Linux User & Access Management

## Objective
Simulate a company environment with three departments (IT, HR, Finance) and implement Linux user, group, directory ownership, and permission management.

## 1. Department Groups Created

- it_team
- hr_team
- finance_team

## 2. Employee Users Created

| Username | Department Group |
|---|---|
| itadmin | it_team |
| hruser | hr_team |
| financeuser | finance_team |

## 3. Department Directories

```bash
/srv/company/IT
/srv/company/HR
/srv/company/Finance
```

## 4. Directory Ownership

Each department directory was assigned to root as owner and the relevant department group.

Example:

```bash
sudo chown root:it_team /srv/company/IT
```

## 5. Directory Permissions

Configured permissions using:

```bash
sudo chmod 2770 /srv/company/IT
sudo chmod 2770 /srv/company/HR
sudo chmod 2770 /srv/company/Finance
```

Permission breakdown:

- 2 – SetGID enabled
- 7 – Owner: Read, Write, Execute
- 7 – Group: Read, Write, Execute
- 0 – Others: No access

## 6. Access Testing

Tested file creation using each department user:

```bash
sudo -u itadmin touch /srv/company/IT/test.txt
sudo -u hruser touch /srv/company/HR/test.txt
sudo -u financeuser touch /srv/company/Finance/test.txt
```

All three users successfully created files in their respective department directories.

Verified file ownership and group assignment using:

```bash
sudo ls -lR /srv/company
```

## 7. Individual User Permissions – ACL

Studied Access Control Lists (ACL) for managing permissions for individual users without changing the permissions of the entire department group.

Example command:

```bash
sudo setfacl -m u:hruser:--- /srv/company/HR
```

Inspect ACL entries:

```bash
getfacl /srv/company/HR
```

Remove an individual ACL entry:

```bash
sudo setfacl -x u:hruser /srv/company/HR
```

Note: Individual ACL configuration was studied. It should be tested and documented separately before being considered a completed practical exercise.

## 8. Skills Practiced

- Linux user management
- Linux group management
- Directory ownership
- File and directory permissions
- chmod and chown
- SetGID
- Access Control Lists (ACL)
- Permission verification and troubleshooting

## Result

Successfully created a simulated company department structure and configured group-based access permissions using Linux commands.
