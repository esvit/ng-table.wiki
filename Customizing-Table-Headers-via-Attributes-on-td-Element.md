It is possible to customize table headers via attributes on the td element without writing complete custom headers as shown in http://bazalt-cms.com/ng-table/example/18. An example is the "header-title" attribute.

    <table ng-table class="table">
      <tr ng-repeat="user in users">
        <td data-title="'Name'" header-title="'Foo'">{{user.name}}</td>
        <td data-title="'Age'" header-title="'Bar'">{{user.age}}</td>
      </tr>
    </table>

Note the double-quote + single quote notation.

You can find possible attribute values in the [directive definition](https://github.com/esvit/ng-table/blob/master/dist/ng-table.js#L825)