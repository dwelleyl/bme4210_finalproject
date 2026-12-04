# BME 4210 - finalproject

## Models tested
The following models were used to segment the dataset S1144: 
- Whole Body CT Segmentation
- Segmentation
- Versatile Imaging Segmentation and Annotation (VISTA-3D)
- Lung_nodule_ct_detection

**NOTE:** The models above were tested for segmenting the lung nodes and trachea. We tested the Swin UNETR BTCV segmentation model, but it did not include lung nodes, so it cannot be in the final list. 

## Chosen Model
The Whole Body CT Segmentation model is our chosen model. It segmented the lung upper lobes, lung middle lobe, lung lower lobes, and trachea. We used this to create our phantom model. 

## Segmentation quality assessment

- Model-to-model comparison - comparison images are on the shared Excel sheet and descriptions are on the shared Word document 
- Robustness check - Ran chosen segmentation model on the dataset S1353
- METHOD 3 -- **Still need**
