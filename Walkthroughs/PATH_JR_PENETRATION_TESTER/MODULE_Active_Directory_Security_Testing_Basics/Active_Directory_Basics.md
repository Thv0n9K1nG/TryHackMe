# Active Directory Basics

Explore the basic concepts and functionality provided by Active Directory.

<img src="images/Active_Directory_Basics_1.png" title="" alt="" width="524"/>

## Task 1. Introduction

Microsoft's Active Directory is the backbone of the corporate world. It simplifies the management of devices and users within a corporate environment.

In this room, we'll take a deep dive into the essential components of Active Directory and assume the role of the new IT admin at THM Inc. As our first task, we have been asked to create a new Active Directory child domain, join a server to the domain, and then review some of the existing controls and configurations in the parent domain. You will be provided with administrative credentials for all servers to perform these configuration changes and complete the tasks ahead.

### Learning Objectives

In this room, we will learn about Active Directory and will become familiar with the following topics:

- What Active Directory is
- What an Active Directory Domain is
- What components go into an Active Directory Domain
- Forests and Domain Trust

### Prerequisites

Before starting this room, you should be familiar with the following:

- General familiarity with Windows
- Concepts covered in [Windows Fundamentals](https://tryhackme.com/module/windows-fundamentals)

### Network Configuration

This room uses a network where you will create your very own Active Directory forest! If this is your first time using networks on TryHackMe, it is suggested that you complete the [Network Room Guide](https://tryhackme.com/room/networkroomguide) first. As a recap, you can use either the AttackBox to connect to this network or download the network OVPN file from the network diagram as shown below:

<img src="images/Active_Directory_Basics_2.png" title="" alt="" width="812"/>

If you are experiencing issues connecting to the network, please refer back to the debugging steps provided in the [Network Guide Room](https://tryhackme.com/jr/networkroomguide). Your subnet range for this network room will be `192.168.10.0/24`.

### Questions

I am ready to learn about Active Directory!

> No answer neded

## Task 2. Windows Domains

### Why Active Directory

Picture yourself administering a small business network with only five computers and five employees. In such a tiny network, you will probably be able to configure each computer separately without a problem. You will manually log in to each computer, create users for those who will use them, and make specific configurations for each employee's account. If a user's computer stops working, you will probably go to their location and it on-site.

While this sounds like a very relaxed lifestyle, let's suppose your business suddenly grows and now has 157 computers and 320 different users located across four different offices. Would you still be able to manage each computer as a separate entity, manually configure policies for each of the users across the network and provide on-site support for everyone? The answer is most likely no.

To overcome these limitations, we can use a Windows domain. Simply put, a **Windows domain** is a group of users and computers under the administration of a given business. The main idea behind a domain is to centralise the administration of common components of a Windows computer network in a single repository called **Active Directory (AD)**. The server that runs the Active Directory services is known as a **Domain Controller (DC)**.

<img src="images/Active_Directory_Basics_3.png" title="" alt="" width="452"/>

The main advantages of having a configured Windows domain are:

- **Centralised identity management:** All users across the network can be configured from Active Directory with minimum effort.
- **Managing security policies:** You can configure security policies directly in Active Directory and apply them to users and computers across the network as needed.

### A Real-World Example

If this sounds a bit confusing, chances are you have already interacted with a Windows domain at some point in your school, university, or workplace.

In school/university networks, you will often be provided with a username and password that you can use on any of the computers available on campus. Your credentials are valid for all machines because whenever you enter them on a machine, the authentication process is forwarded back to Active Directory, where your credentials are checked. Thanks to Active Directory, your credentials don't need to be stored on each machine and are available across the network.

Active Directory is also the component that allows your school/university to restrict your access to the control panel on its machines. Policies will usually be deployed across the network so you don't have administrative privileges on those computers.

### Questions

What is the name of the server that runs Active Directory services?

> Domain Controller

## Task 3. Active Directory

### Parent Domain

We will now be working in the parent (or root) domain of our Active Directory forest. This is the TryHackMe (`THM.LOC`) domain. Connect to the Domain Controller (`ROOTDC.THM.LOC`) through RDP using the following credentials:

<img src="images/Active_Directory_Basics_4.png" title="" alt="" width="640"/>

### Active Directory Domain Service

The core of any Windows Domain is the **Active Directory Domain Service (AD DS)**. This service acts as a catalogue that stores information of all of the "objects" that exist on your network. Amongst the many objects supported by AD, we have users, groups, machines, printers, shares and many others. Let's look at some of them:

**Users**

Users are one of the most common object types in Active Directory. Users are one of the objects known as **security principals**, meaning they can be authenticated by the domain and assigned privileges over **resources** like files or printers. You could say that a security principal is an object that can act on network resources.

Users can be used to represent two types of entities:

- **People:** Users will generally represent individuals in your organisation who need to access the network, such as employees.
- **Services:** You can also define users for services such as IIS or MSSQL. Every service requires a user to run, but service users differ from regular users, as they only have the privileges needed to run their specific service.

**Machines**

Machines are another type of object in Active Directory; for every computer that joins the Active Directory domain, a machine object is created. Machines are also considered "security principals" and are assigned an account just as any regular user. This account has somewhat limited rights within the domain itself.

The machine accounts themselves are local administrators on the assigned computer; they are generally not supposed to be accessed by anyone except the computer itself, but as with any other account, if you have the password, you can use it to log in.

> **Note:** Machine account passwords are automatically rotated and typically consist of 120 random characters.

Identifying machine accounts is relatively easy. They follow a specific naming scheme. The machine account name is the computer's name followed by a dollar sign. For example, a machine named `ROOTDC` will have a machine account called `ROOTDC$`.

**Security Groups**

If you are familiar with Windows, you probably know that you can define user groups to assign access rights to files or other resources to entire groups rather than individual users. This allows for better manageability as you can add users to an existing group, and they will automatically inherit all of the group's privileges. Security groups are also considered security principals and can therefore have privileges over network resources.

Groups can contain both users and machines as members. If needed, groups can include other groups as well.

Several groups are created by default in a domain that can be used to grant specific privileges to users. As an example, here are some of the most important groups in a domain:

| **Security Group** | **Description** |
| --- | --- |
| Domain Admins | Users of this group have administrative privileges over the entire domain. By default, they can administer any computer on the domain, including the DCs. |
| Server Operators | Users in this group can administer Domain Controllers. They cannot change any administrative group memberships. |
| Backup Operators | Users in this group are allowed to access any file, ignoring their permissions. They are used to perform backups of data on computers. |
| Account Operators | Users in this group can create or modify other accounts in the domain. |
| Domain Users | Includes all existing user accounts in the domain. |
| Domain Computers | Includes all existing computers in the domain. |
| Domain Controllers | Includes all existing DCs on the domain. |

You can obtain the complete list of default security groups from the [Microsoft documentation](https://docs.microsoft.com/en-us/windows/security/identity-protection/access-control/active-directory-security-groups).

### Active Directory Users and Computers

To configure users, groups or machines in Active Directory, we need to log in to the Domain Controller and run "Active Directory Users and Computers" from the Start menu:

<img src="images/Active_Directory_Basics_5.png" title="" alt="" width="415"/>

This will open up window that shows the hierarchy of users, computers, and groups in the domain. These objects are organised in **Organizational Units (OUs),** which are container objects that allow you to classify users and machines. OUs are mainly used to define sets of users with similar policing requirements. The people in the Sales department of your organisation are likely to have a different set of policies applied to them than those in IT, for example. Keep in mind that a user can belong to only one OU at a time.

Checking our machine, we can see that there is already an OU called `THM` with five child OUs for the IT, Management, Marketing, R&D, and Sales departments. It is very typical to see the OUs mimic the business's structure, as it allows for efficiently deploying baseline policies that apply to entire departments. Remember that while this would be the expected model most of the time, you can define OUs arbitrarily. Feel free to create a new OU called `Students` just for fun by right-clicking the `THM` OU and selecting **New**, then **Organization Unit**.

<img src="images/Active_Directory_Basics_6.png" title="" alt="" width="915"/>

If you open any OUs, you can see the users they contain and perform simple tasks like creating, deleting, or modifying them as needed. You can also reset passwords if needed (pretty useful for the helpdesk):

<img src="images/Active_Directory_Basics_7.png" title="" alt="" width="913"/>

You probably noticed already that there are other default containers apart from the `THM` OU. These containers are created by Windows automatically and contain the following:

- **Builtin:** Contains default groups available to any Windows host.
- **Computers:** Any machine joining the network will be put here by default. You can move them if needed.
- **Domain Controllers:** Default OU that contains the DCs in your network.
- **Users:** Default users and groups that apply to a domain-wide context.
- **Managed Service Accounts:** Holds accounts used by services in your Windows domain.

### Security Groups vs OUs

You are probably wondering why we have both groups and OUs. While both are used to classify users and computers, their purposes are entirely different:

- **OUs** are handy for **applying policies** to users and computers, including specific configurations that apply to sets of users based on their roles in the enterprise. Remember, a user can only be a member of a single OU at a time, as it wouldn't make sense to apply two different sets of policies to a single user.
- **Security Groups**, on the other hand, are used to **grant permissions over resources**. For example, you can use groups to allow some users to access a shared folder or a network printer. A user can be a part of many groups, which is needed to grant access to multiple resources.

### Questions

Which group normally administers all computers and resources in a domain?

> Domain Admins

What would be the name of the machine account associated with a machine named TOM-PC?

> TOM-PC$

## Task 4. Authentication Methods

