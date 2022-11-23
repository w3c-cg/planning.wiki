```xml
<domain xmlns="..." xmlns:ext="..." xml:base="..." version="0.1.6">
  <head>
    <import src="..." />
  </head>
  <body>
    <types>
      <type about="http://example.com/domain#room">
        <meta type="application/rdf+xml">...</meta>
        <definition type="...">...</definition>
      </type>
    </types>
    <predicates>
      <predicate about="http://example.com/domain#at-robby" parameters="1">...</predicate>
    </predicates>
    <operators>
      <operator about="http://example.com/domain#move" parameters="2"
                onenter="move_onenter" ext:duration="move_duration">
        <meta type="application/rdf+xml">...</meta>
        <parameters>
          <parameter name="from" />
          <parameter name="to" />
          <guard type="text/sparql+calculus">
            <![CDATA[
              PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
              PREFIX domain: <http://example.com/domain#>
              ASK
              {
                rdf:type(?from, domain:room).
                rdf:type(?to, domain:room).
                ?from != ?to.
              }
            ]]>
          </guard>
        </parameters>
        <preconditions type="text/sparql+calculus">
          <![CDATA[
            PREFIX domain: <http://example.com/domain#>
            ASK
            {
              domain:at-robby(?from).
            }
          ]]>
        </preconditions>
        <effects type="text/sparul+calculus">
          <![CDATA[
            PREFIX domain: <http://example.com/domain#>
            DELETE DATA
            {
              domain:at-robby(?from).
            }
            INSERT DATA
            {
              domain:at-robby(?to).
            }
          ]]>
        </effects>
        <script type="text/javascript">
          <![CDATA[
            function move_onenter(a, s)
            {
              console.log('solver ' + s.name + ' entering action ' + a.name);
            }
            function move_duration(a, s)
            {
              /* ... */
            }
          ]]>
        </script>
      </operator>
    </operators>
  </body>
</domain>
```