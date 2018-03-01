# Import shipment from CSV data file

EXI allows to fill in a shipment uploading a CSV file. Such file should contain information about the sample, container, parcel and diffraction plan. Some parameters are mandatory and others will be optional.

## What is a CSV file?

A CSV file is a plain text format mainly used to store tabular data. CSV means Comma-Separated Values then each value is separated with a comma. Example:
```
myParcelName,myContainer,Unipuck,1,5HT3,sample1,barcode,Default,P1,90,90,90,0,0,0,beam,1,111,11,1,P121,smiles,comments
```

This line describes a sample located in a parcel called 'myParcelName' that contains one container called 'myContainer' which type is Unipuck.

If a column has no value then it is left empty. Example:
```
myParcelName,myContainer,Unipuck,1,5HT3,sample1,,,,,,,,,,,,,,,,,
```

## Why a CSV file and not a Excel file?

CSV is a stardard format capable to be read for all different operating systems and it does not depend on any program.

## Supported format

| Value           |           | Description                                                             | Example |
|-----------------|-----------|-------------------------------------------------------------------------|---------|
| **parcelName**       | mandatory | identifier of the parcel                                                |         |
| **containerName**   | mandatory | identifier of the container                                             |         |
| **type**            | mandatory | Controlled list: Unipuck, Spinepuck                                     |         |
| **position**        | mandatory | sample position within the container                                    |         |
| **protein acronym**| mandatory | Acronym of the protein. It should exist in ISPyB. It is case sensitive. |         |
| **sample acronym**  | mandatory | Name of the sample that should be unique within the shipment            |         |
| Pin Barcode     | optional  |                                                                         |         |


## Rules

1. **Parcel name** can not be empty and has to be unique for this shipment
2. **Container name** can not be empty and has to be unique for this shipment
3. **Container type** is a controlled list of values (case sensitive): Unipuck or Spinepuck 
4. **Sample position** has to be an integer and depends on container type. If container type is Unipuck then accepted values are between 1 and 16. In case of Spinepuck values should be in the range of 1 and 10.
5. **Protein** has to be in the list of proteins of your proposal (case sensitive)
6. **Sample name** and the protein attached has to be unique for the **whole proposal**. That means that it will not be possible to have the same sample described twice in the same proposal (even from various shipments).

