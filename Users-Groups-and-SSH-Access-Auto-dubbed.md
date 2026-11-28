This section covers how to create local users, organize them into groups, assign administrative permissions, and securely enable SSH access in OPNsense.
# 1. User management
Navigate to:
System → Access → Users
<img width="1278" height="574" alt="image" src="https://github.com/user-attachments/assets/49f4b2ab-2d17-466c-b8d5-99818cb5ee17" />

You can create individual accounts for administrators and other users.

## Recommended configuration:
- Create a separate account for each administrator.
- Use strong, unique passwords.
- Assign users to appropriate groups.
- Configure SSH public keys where SSH access is required.
- Avoid sharing the root account.

# 2. Group management
Navigate to:
System → Access → Groups
<img width="3230" height="810" alt="image" src="https://github.com/user-attachments/assets/6ab5210c-35a0-473e-b522-3f9f6f3f7c94" />
Groups simplify permission management.

For example:
| Group     | Permissions                 |
|-----------|-----------------------------|
| admins    | Full administrative access  |
| operators | Limited administration     |
| readonly  | Read-only access            |

You can assign privileges to groups instead of configuring permissions individually for every user.

Official documentation: OPNsense – Local Users & Groups: https://docs.opnsense.org/manual/how-tos/user-local.html
# 3. Enable SSH access
Navigate to:

System → Settings → Administration

Find the Secure Shell section.
<img width="1760" height="919" alt="image" src="https://github.com/user-attachments/assets/83dc1ee7-dc53-422b-8f58-a5e51c88e9a7" />
# 4. Configure SSH public-key authentication

For secure SSH access:

1. Generate an SSH key pair on your administration computer.
2. Copy your public key.
3. Navigate to System → Access → Users.
4. Edit the appropriate user.
5. Set a valid login shell (not /sbin/nologin).
6. Paste your public key into Authorized keys.
7. Save the configuration.


#### Example key generation on Linux:


  ssh-keygen -t ed25519 -C "opnsense-admin"

#### Connect to OPNsense:
 
 ssh admin@192.168.1.1

#### If you use a custom port:

  ssh -p 2222 admin@192.168.1.1 # or the ip address of your server 

#### 5. Important security recommendations

- Disable SSH root login.
- Prefer SSH key authentication over passwords.
- Give each administrator an individual account.
- Apply the principle of least privilege.
- Restrict SSH access to trusted management networks.
- Keep a working console or GUI recovery method before changing SSH settings.
