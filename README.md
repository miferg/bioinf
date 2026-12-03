# bioinf
My housekeeping bioinformatics scripts 

## cheatsheet

### bash

- make sequential

```bash
awk 'BEGIN{RS=">";FS="\n"}NR>1{seq="";for (i=2;i<=NF;i++) seq=seq""$i; print ">"$1"\n"seq}' $1
```
### python

#### iTOL

- colstrip

```python
d_class2col = {'Insecta_50557':'#577590',
 'Malacostraca_6681':'#43aa8b',
 'Arachnida_6854':'#90be6d',
 'Branchiopoda_6658':'#f9c74f',
 'Thecostraca_116172':'#f8961e',
 'Collembola_30001':'#f3722c',
 'Copepoda_6830':'#f94144'}

with open('tree.itol.phylum_colstrip.txt','w') as outfile:
    outfile.write('DATASET_COLORSTRIP\nSEPARATOR SPACE\nDATASET_LABEL Class\nCOLOR #c9c9ff\nCOLOR_BRANCHES 1\nDATA\n')
    for _,crow in meta.iterrows():
        cname = crow['taxon_id']
        if crow['class'] in d_class2col.keys():
            clabel = crow['class']
            acolor = d_class2col[clabel]
            row = [cname, acolor, clabel]
            outfile.write(' '.join(row) + '\n')
```

- binary heatmap

```python
tax_list = list(meta['order'].value_counts().loc[meta['order'].value_counts()>10].index)
' '.join(tax_list)

with open('tree.itol.order_heatmap.txt','w') as outfile:
    outfile.write('DATASET_HEATMAP\nSEPARATOR SPACE\nDATASET_LABEL order_heatmap\nCOLOR #ff0000\n')
    outfile.write('FIELD_LABELS ')
    outfile.write(' '.join(tax_list) +'\n')
    outfile.write('COLOR_MIN #FFFFFF\n')
    outfile.write('COLOR_MAX #999999\n')
    outfile.write('DATA\n')
    for _,crow in meta.iterrows():
        cname = crow['taxon_id']
        trow = [cname]
        for corder in tax_list:
            if crow['order'] == corder:
                trow.append('1')
            else:
                trow.append('0')
        outfile.write(' '.join(trow) +'\n')
```

- text popup

```python
with open('tree.itol.order_popup.txt','w') as outfile:
    outfile.write('POPUP_INFO\nSEPARATOR SPACE\nDATA\n')
    for _,crow in meta.iterrows():
        cname = crow['taxon_id']
        clabel = cname+'__'+crow['class']+'__'+crow['order']
        row = [cname, 'taxonomy', clabel]
        outfile.write(' '.join(row) + '\n')
```
