#

## ComputeTable 

```
package com.abc.widget;

import org.metaworks.annotation.Range;
import org.metaworks.annotation.ServiceMethod;

import java.util.ArrayList;
import java.util.List;

/**
 * Created by jjy on 2016. 9. 1..
 */
public class ComputeTable {

   List<ComputeTableRow> computeTableRowList;

    public List<ComputeTableRow> getComputeTableRowList() {
        return computeTableRowList;
    }

    public void setComputeTableRowList(List<ComputeTableRow> computeTableRowList) {
        this.computeTableRowList = computeTableRowList;
    }


    public ComputeTable(){

        setComputeTableRowList(new ArrayList<ComputeTableRow>());

        getComputeTableRowList().add(new ComputeTableRow());

    }


    @ServiceMethod(callByContent = true)
    public void addRow(){
        getComputeTableRowList().add(new ComputeTableRow());
    }
}

```


## ComputeTableRow

```
package com.abc.widget;

import org.metaworks.EventContext;
import org.metaworks.annotation.AutowiredFromClient;
import org.metaworks.annotation.Face;
import org.metaworks.annotation.Range;
import org.metaworks.annotation.ServiceMethod;

/**
 * Created by jjy on 2016. 9. 1..
 */
@Face(ejsPathForArray = "dwr/metaworks/genericfaces/CleanArrayFace.ejs")
public class ComputeTableRow {

    String column;
        public String getColumn() {
            return column;
        }
        public void setColumn(String column) {
            this.column = column;
        }

    String function;
        @Range(
                options={"sum", "avg", "round"},
                values={"sum", "avg", "round"}


        )
        public String getFunction() {
            return function;
        }
        public void setFunction(String function) {
            this.function = function;
        }

    int n;
        public int getN() {
            return n;
        }
        public void setN(int n) {
            this.n = n;
        }

    String formula;
        public String getFormula() {
            return formula;
        }
        public void setFormula(String formula) {
            this.formula = formula;
        }

    boolean isDeleted;
        public boolean isDeleted() {
            return isDeleted;
        }
        public void setDeleted(boolean isDeleted) {
            this.isDeleted = isDeleted;
        }



    @ServiceMethod(target=ServiceMethod.TARGET_SELF, inContextMenu = true)
    public void remove(){
        setDeleted(true);
    }

    @ServiceMethod(target=ServiceMethod.TARGET_SELF, eventBinding = EventContext.EVENT_CHANGE, bindingFor = "function", callByContent = true, inContextMenu = true)
    public void refresh(){

        setFormula(getFunction() + "(" + getColumn() + ", " + getN() + ")");

    }

}

```

## ComputeTable.ejs
```
<table>


    <tr>
        <th>Column</th>
        <th>Function</th>
        <th>N</th>
        <th>Formula</th>
    </tr>

    <%=fields.computeTableRowList.here()%>

</table>


<%=methods.addRow.here()%>
```


## ComputeTableRow.ejs

```
<!--replace-->

<%
 if(!value.deleted){
%>

<tr id="objDiv_<%=objectId%>">

    <td><%=fields.column.here()%></td>
    <td><%=fields.function.here()%></td>
    <td><%=fields.n.here()%></td>
    <td><%=fields.formula.here()%></td>

</tr>

<%
 }
%>

```