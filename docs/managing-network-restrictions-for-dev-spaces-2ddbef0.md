<!-- loio2ddbef095e2c471f9af5792ef7734ee1 -->

# Managing Network Restrictions for Dev Spaces

Create rules to block outbound communication from all dev spaces in your tenant to the specified network destinations.

The following types of network restrictions are supported:

-   *Domain / URL*: Restrict access to specified domains, URL paths, and HTTP methods.
-   *Git Repository*: Restrict Git access to specified Git servers or organizations.
-   *IP Range*: Restrict access to specified IP addresses or IP ranges.
-   *Port / Protocol*: Restrict outbound communication based on TCP ports.

When outbound traffic matches an enabled rule, the restriction configured for that rule is applied. The effect depends on the rule type and its configuration.



<a name="loio2ddbef095e2c471f9af5792ef7734ee1__prerequisites"/>

## Prerequisites

-   You must have administrator permissions in the subaccount.



<a name="loio2ddbef095e2c471f9af5792ef7734ee1__creating-a-network-rule"/>

## Creating a Network Rule

1.  Open the Admin Tool.
2.  Navigate to *Network Management*.
3.  Choose *Add Rule*.
4.  Select the rule type.
5.  Configure the rule parameters.
6.  Optionally, enter a description.
7.  Choose *Add Rule*.
8.  Use the *Enforce Rule* switch to control whether the rule is active.
    -   If the switch in enabled, the rule is enforced and immediately affects the dev space traffic.
    -   If the switch in disabled, the rule is stored but not enforced.




<a name="loio2ddbef095e2c471f9af5792ef7734ee1__domain-url-rules"/>

## Domain / URL Rules

Use a Domain / URL rule to restrict access to a domain, URL path, or specific HTTP methods.

Configure the following parameters:


<table>
<tr>
<th valign="top">

Parameter

</th>
<th valign="top">

Instruction

</th>
<th valign="top">

Example

</th>
</tr>
<tr>
<td valign="top">

Host

</td>
<td valign="top">

Enter the domain name to restrict. The specified host and all subdomains are included.

</td>
<td valign="top">

`example.com`

</td>
</tr>
<tr>
<td valign="top">

Path

</td>
<td valign="top">

Optionally restrict a specific path. If no path is specified, the rule applies to all paths on the host.

</td>
<td valign="top">

-   `/api/private/`
-   `/admin/`



</td>
</tr>
<tr>
<td valign="top">

HTTP Methods

</td>
<td valign="top">

Optionally select one or more HTTP methods. If no methods are selected, all requests matching the host and path are blocked, including all methods.

</td>
<td valign="top">

-   `GET`
-   `POST`
-   `PUT`
-   `PATCH`
-   `DELETE`
-   `HEAD`
-   `OPTIONS`



</td>
</tr>
</table>

For example, in this configuration, all requests to `https://example.com/api/private/*` are blocked, except for GET and POST requests.:


<table>
<tr>
<th valign="top">

Field

</th>
<th valign="top">

Value

</th>
</tr>
<tr>
<td valign="top">

Host

</td>
<td valign="top">

example.com

</td>
</tr>
<tr>
<td valign="top">

Path

</td>
<td valign="top">

/api/private/\*

</td>
</tr>
<tr>
<td valign="top">

Methods

</td>
<td valign="top">

GET, POST

</td>
</tr>
</table>



<a name="loio2ddbef095e2c471f9af5792ef7734ee1__git-repository-rules"/>

## Git Repository Rules

Use a Git Repository rule to restrict access to Git repositories hosted on a Git server.

Configure the following parameters:

-   Git Server with Optional Organization: Specify a Git server and optionally limit the rule to a specific organization.

    For example:

    -   `github.com`
    -   `github.com/my-organization`
    -   `gitlab.com/platform-team`

-   Access:
-   The following access modes are supported:


    <table>
    <tr>
    <th valign="top">

    Option
    
    </th>
    <th valign="top">

    Description
    
    </th>
    </tr>
    <tr>
    <td valign="top">
    
    Deny All
    
    </td>
    <td valign="top">
    
    Blocks access to matching repositories.
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    Read Only
    
    </td>
    <td valign="top">
    
    Allows read-only access to matching repositories.
    
    </td>
    </tr>
    </table>
    



<a name="loio2ddbef095e2c471f9af5792ef7734ee1__ip-range-rules"/>

## IP Range Rules

Use an IP Range rule to restrict access to specific IP addresses or ranges.

For example:

Single IP address:

```
10.0.0.5
```

IP range:

```
10.0.0.0/24
```



<a name="loio2ddbef095e2c471f9af5792ef7734ee1__port-protocol-rules"/>

## Port / Protocol Rules

Use a Port / Protocol rule to restrict outbound communication based on ports and protocols. Port-based restrictions are supported only for TCP traffic.

The rule blocks outbound communication on the specified TCP ports.

For example:

Single port:

```
TCP/443
```

Port range:

```
TCP/1000-3000
```



<a name="loio2ddbef095e2c471f9af5792ef7734ee1__searching-and-filtering-rules"/>

## Searching and Filtering Rules

In *Network Management*, use the search field to find rules by target or description. Use the *Type* filter to display rules by category.



<a name="loio2ddbef095e2c471f9af5792ef7734ee1__editing-a-rule"/>

## Editing a Rule

1.  In *Network Management*, locate the rule.
2.  Choose the *Edit* icon.
3.  Modify the rule settings.
4.  Save the changes.

Changes to enabled rules take effect immediately.



<a name="loio2ddbef095e2c471f9af5792ef7734ee1__deleting-a-rule"/>

## Deleting a Rule

1.  In *Network Management*, locate the rule.
2.  Choose the *Delete* icon.
3.  Confirm the action.

The rule is permanently removed from the tenant configuration and is no longer enforced for dev spaces.

