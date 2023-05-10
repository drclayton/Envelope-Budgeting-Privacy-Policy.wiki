# Latest Filed Bill
- First handle the Bill Status side by running stored procedure in NCGASQLBA -> BillStatus2021 -> Programmability -> Stored Procedures -> bs_sp_DeleteOneBill
```
EXEC BillStatus2021..bs_sp_DeleteOneBill 'S', 100
```

- Next handle GARDS side by running stored procedure in NCGASQLBA -> GARDS2021 -> Programmability -> Stored Procedures -> spDeleteBill
```
EXEC GARDS2021..spDeleteBill 'S', 100
```

- Delete files related to the bill located in the subfolders located here: 
```
\\ncgawebpub\E$\inetpub\www\sessions\2021\Bills\Senate\
```

# Not Latest Filed Bill
- Nothing can be done easily on our end.