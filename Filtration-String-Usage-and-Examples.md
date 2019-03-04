## Introduction

This wiki page serves to help users of **bvf** better understand **filtration strings** and ways to compose useful unix pipelines using **bvf**.

## More About Filtration Strings

**Filtration strings** are the language that **bvf** uses to filter .tsv files.<br/>
A single **filtration string** is made up of four discrete components:<br/><br/>
`;COLUMNOFFILTRATION:STRUCTURE~OPERATION~COMPARISON;`<br/><br/>
- **Column of Filtration**: The column that **bvf** filters on.
- **Structure**: The structure of the data within the column that **bvf** filters on.
- **Operation**: The operation to perform on the data within the column that **bvf** filters on.
- **Comparison**: The comparison to perform on the operation-transformed data within the column that **bvf** filters on.
