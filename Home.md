Welcome to the fieldbugs1 wiki!

Plug-ins that don't work (correctly) with **Grails 3.3.x (but did with Grails 2.x):
 - https://github.com/pledbrook/grails-shiro
   - not working with the latest Grails 3.3.x
   - not having support for the latest Shiro version.
 - https://grails.org/plugin/searchable
   - does not exist for Grails 3.3.x 
   - https://plugins.grails.org/plugin/puneetbehl/elasticsearch should be used instead, but:
     - ? does requires open ports ?
     - is supposed compatible but missing controller and views: the `searchable` plug-in was working without any coding.
 - https://grails.org/plugin/weak-ssl
    - does not exist for Grails 3.3.x 
 - https://bitbucket.org/ben-wilson/grails-datatables
    - does not exist for Grails 3.3.x 
    - provides the very important [Server Integration](https://www.datatables.net/manual/server-side) for https://www.datatables.net/ when rendering views with more than a few hundred rows.