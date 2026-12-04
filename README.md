# BME 4210 - final project

## Distinct and connected abdominal structures
We focused on the lung upper lobes, lung middle lobe, lung lower lobes, and trachea.

## Clinical scenario
The clinical scenario is planning radiation therapy, specifically conventional radiation therapy. 
Our shared Word document contains the clinical workflow, segmentation use, and the accuracy/completeness the clinical task demands. 

## Models tested
The following models were used to segment the dataset S1144: 
- Whole Body CT Segmentation
- Segmentation
- Versatile Imaging Segmentation and Annotation (VISTA-3D)
- Lung_nodule_ct_detection

**NOTE:** The models above were tested for segmenting the lung nodes and trachea. We tested the Swin UNETR BTCV segmentation model, but it did not include lung nodes, so it cannot be in the final list. 

The segmentations from the Whole Body CT Segmentation model used to make the 3FM file, as well as the 3FM file itself, are in model_wholeBody_ct_segm/wholebody_lunglobes_trachea

## Chosen Model
We chose the Whole Body CT Segmentation model. It segmented the lung upper lobes, lung middle lobe, lung lower lobes, and trachea. We used this to create our phantom model. 

## Segmentation quality assessment

- Model-to-model comparison - comparison images are on the shared Excel sheet and descriptions are on the shared Word document 
- Robustness check - Ran the chosen segmentation model on the dataset S1353
- METHOD 3 -- **Still need**
