Java Relational mapping between @OneToMany And @ManyToOne issue
---------------------------------------------------------------
Some time we face a issue that creating relational mapping @OneToMany -- @ManyToOne between to entity

in this patern we face a issue like 'Could not determine type for: java.util.Collection, at table: vendor_template'
```java
@OneToMany(mappedBy = "vendorTemplateById")
public Collection<TblProductInventoryEntity> getTblProductInventoryByInventoryId() {
    return tblProductInventoryByInventoryId;
}

public void setTblProductInventoryByInventoryId(Collection<TblProductInventoryEntity> 
    tblProductInventoryByInventoryId) {
        this.tblProductInventoryByInventoryId = tblProductInventoryByInventoryId;
    }
```

**solution** 
map the field definition when declare the collection
```java
@OneToMany(mappedBy = "vendorTemplateById")
private Collection<TblProductInventoryEntity> tblProductInventoryByInventoryId;
```