### Basic print value
`${pdict.name}`
###  Pipeline Dictionary to Global Variable
pdict	keys - Alternatives <br/>
`session, request, customer, request.httpParameterMap, request.pageMetaData, session.forms`
### print value in script tag

`<script>
 function test() {
            return {
                'name': <isprint value="${JSON.stringify(pdict.name)}" encoding="off"/>
            }
        }
</script>`
```ruby
  def foo
    puts 'bar'
  end
```
