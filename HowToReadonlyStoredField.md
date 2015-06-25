### How to filter data in a view according to connected user###


The feature is implemented by the `DefaultFilter` node at model or view level.

For example, suppose that in your config.yaml file the login `ReadUserCommandText` is implemented as in the following:

```yaml
.....
  ReadUserCommandText: |
    select
      A.ID AS USER_NAME, a.PASSWD AS PASSWORD_HASH, 
      a.SYSYEM as SYSTEM, E.ID AS EMPLOYEEID, E.DX AS EMPLOYEEDX
      from APPUSER A 
      LEFT JOIN employee E ON E.APPUSERCLASS = 'TISUser' AND E.APPUSERID = A.ID
```