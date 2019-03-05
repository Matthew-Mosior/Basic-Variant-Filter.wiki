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

## Supported Structures within Filtration Strings

The following structures are supported by **bvf**:<br/>
- **x,y**: This structure should be used for two-piece data (i.e. 32,54)
- **x**: This structure should be used for one-piece data (2.241)

## Supported Operations within Filtration Strings

The following operators are supported by **bvf**:<br/>
- **+** : Addition
- **-** : Subtraction
- **|** : Null (do nothing)

## Supported Operations within Filtration Strings

The following operators are supported by **bvf**:<br/>
- **>=** : Greater than or equal to
- **<=** : Less than or equal to 
- **==** : Equality 

## Filtration String Examples

The following examples will help guide users through more complex filtration situations.<br/><br/>
**Example 1: Simple cat** -> This example shows the default behavior of the program.<br/><br/>

|File                                                                                                                 
                                                                                                      |Input                  
              |Output                                                                                                      
                                                                                                                |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|TUMOR.AD	NORMAL.AD	TUMOR.AF	MUTATION<br>22,42	1,3	2.3	missense<br>34,56	6,4	6.6	noncoding<br>TUMOR.AD	NORMAL.AD	TUMOR.AF	MUTATION<br>23,42	45,32	4.5	missense|`$ ./bvf inputfile.tsv`|TUMOR.AD	NORMAL.AD	TUMOR.AF	MUTATION<br>22,42	1,3	2.3	missense<br>34,56	6,4	6.6	noncoding<br>TUMOR.AD	NORMAL.AD	TUMOR.AF	MUTATION<br>23,42	45,32	4.5	missense|
