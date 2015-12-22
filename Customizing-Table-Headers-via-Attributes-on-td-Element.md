It is possible to customize table headers via attributes on the td element without writing complete custom headers as shown in http://ng-table.com/#/formatting/demo-custom-header. An example is the "header-title" attribute.

    <table ng-table class="table">
      <tr ng-repeat="user in users">
        <td data-title="'Name'" header-title="'Foo'">{{user.name}}</td>
        <td data-title="'Age'" header-title="'Bar'">{{user.age}}</td>
      </tr>
    </table>

Note the double-quote + single quote notation. Ex: `"'Name'"`

Supported Attributes:
- `filter`
- `filter-data`
- `groupable`
- `header` - value can be a ng-template id. [See example](http://ng-table.com/#/formatting/demo-custom-header)
- `header-class`
- `header-title`
- `ng-if`
- `sortable`
- `title`
- `title-alt`

You can find possible attribute values in the [directive definition](https://github.com/esvit/ng-table/blob/master/dist/ng-table.js#L1717)