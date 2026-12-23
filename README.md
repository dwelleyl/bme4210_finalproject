# BME 4210 - Final Project

Group: Lauren Dwelley, Nolan Frey, Radhika Pawar, Anay Amoah

**Presentation and Excel files:**

- BME4210_FinalProject_modelcomparison.xlsx - This has 2 sheets. The first sheet contains a table of the training data used for the pre-trained segmentation models we tested. The second sheet contains the model-to-model comparison images.
  
- bme4210_finalproject_presentation.pptx - Presentation for this project. It includes slides for the clinical scenario & anatomical structure choice, tested model training data, model selection & segmentation quality checks, final segmentation, 3D volume & printed phantom, optical CT acquisition & reconstruction, and a scan of our final 3D volume. 


## Distinct and connected abdominal structures
We focused on the lung upper lobes, lung lower lobes, the lung's right middle lobe, and the trachea.


## Clinical scenario
The clinical scenario is planning radiation therapy, specifically conventional radiation therapy. 
Our shared Word document contains the clinical workflow, segmentation use, and the accuracy/completeness the clinical task demands. 

## Models tested
The following models were used to segment the dataset S1144: 
- Whole Body CT Segmentation
- Segmentation
- Versatile Imaging Segmentation and Annotation (VISTA-3D)
- Lung_nodule_ct_detection

**NOTE:** The models above were tested for segmenting the lung nodes and trachea. We tested the Swin UNETR BTCV segmentation model, but it did not include lung nodes, so we did not include it in the final presentation.  

The segmentations from the Whole Body CT Segmentation model used to make the 3FM file, as well as the 3FM file itself, are in model_wholeBody_ct_segm/wholebody_lunglobes_trachea

## Chosen Model
We chose the Whole Body CT Segmentation model. It segmented the lung upper lobes, lung middle lobe, lung lower lobes, and trachea. We used this to create our phantom model. 

## Segmentation quality assessment

1. Model-to-model comparison - compared the Whole Body CT segmentation model and the Segmentation model segmentation masks for slice 114 for all 3 views. The comparison images are in the Excel sheet, and descriptions are in the Word document.
2. Robustness check - Ran the chosen segmentation model on the dataset S1353. 
3. Slice-by-slice comparison - compared segmentation images from the Whole Body CT Segmentation, VISTA 3D, and Lung Nodule CT Detection models.


## 3D Model 

We used the segmentations from the Whole Body CT segmentation model. We created a volume in MATLAB with these segmentations. Then we imported it into Bamboo Studio to slice the volume for printing. We used the Bambu Lab X2D printer to print the 3D model.

## Optical CT data

We used the OCT scanner to scan our 3D model.

### Contribution by Section 

Clinical Scenario & Anatomical Structure Choice - Lauren Dwelley 

Model Testing 
- Whole Body CT segmentation model & Segmentation model - Lauren Dwelley
- VISTA-3D model - Nolan Frey
- Lung Nodule CT Detection model - Radhika Pawar

Segmentation Quality Check 
- Model-to-model comparison - Lauren Dwelley
- Robustness check - Lauren Dwelley
- Slice-to-slice comparison - Nolan Frey

3D Model Print 
- Converting MONAI Labels to 3MF file - Lauren Dwelley  
- Importing volume & configuring settings in Bamboo Studio - Nolan Frey
- Volume cuts/slices for printing - Nolan Frey & Anay Amoah

Optical CT Acquisition, Reconstruction, & 3D display of Reconstruction Volume 
- OCT Scan - Nolan Frey & Radhika Pawar
- Reconstruction - Radhika Pawar
- Displaying 3D Reconstruction Volume - Radhika Pawar 





