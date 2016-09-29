Welcome to the knockout.jqueryDataTables wiki!

Here is an example utilization of the binder


    <script src="Scripts/ko-binders/knockout.jqueryDataTables-1.0.js"></script>
    <table>
        <thead>
            <tr>
                <th>
                    
                </th>
                <th>First Name</th>
                <th>Last Name</th>
            </tr>
        </thead>
        <tbody data-bind="jqDataTable: DataTableOptions, data: DataRows">
            <tr>
                <td>
                    <button data-bind="click: $parent.RemoveRow" type="button">Remove</button>
                </td>
                <td>
                    <span data-bind="text: FirstName"></span>
                </td>
                <td>
                    <span data-bind="text: LastName"></span>
                </td>
            </tr>
        </tbody>
    </table>

    <button data-bind="click: AddDummy" type="button">Add Row</button>
     <button data-bind="click: BulkAddDummy" type="button">Add 100 Row</button>

    <script type="text/javascript">

        var personVM = function (firstName, lastName) {
            var self = this;
            self.FirstName = ko.observable(firstName);
            self.LastName = ko.observable(lastName);
        }

        var simpleVM = function () {
            var self = this;

            self.DataRows = ko.observableArray([
                new personVM('Darth', 'Vader'),
                new personVM('Luke', 'Skywalker'),
                new personVM('George', 'Lucas')
            ]);
            self.DataTableOptions = {
                columns: [
                    { orderable: false, searchable: false, data: 'FirstName' },
                    {data: 'FirstName'},
                    {data: 'LastName'}
                ]
            };
            self.RemoveRow = function (item) {
                self.DataRows.remove(item);
            }
            self.BulkAddDummy = function () {
                var data = self.DataRows();

                for (var x = 0; x < 100; x++) {
                    data.push(new personVM('Random' + x, 'Person'));
                }

                self.DataRows(data);
                
            }
            self.AddDummy = function () {
               
                    self.DataRows.push(new personVM());
            }
        }

        var thisVM = new simpleVM();

        ko.applyBindings(thisVM);


    </script>
