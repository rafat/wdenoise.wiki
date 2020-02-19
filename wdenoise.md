# WDenoise Class ( wdenoise ) and Functions for 1D denoising

### wdenoise Initialization
```
wdenoise_object wdenoise_init(length,J,wname);


// length - Signal length
// J - Number of Wavelet Decomposition Levels
// wname - Name of the wavelet used

```

### WDenoise Execution

```
wdenoise(obj, input,output)


// obj - wdenoise object
// input - Noisy input of length obj->N
// output - Denoised output of length obj-> N

```

### wdenoise Object Parameters

```
        int N; //signal length
	int J; // Levels of Wavelet decomposition
        double qval; // FDR shrink q value
	char wname[10]; //Wavelet name
	char wmethod[10]; //Wavelet decomposition method - dwt or swt
	char cmethod[10]; //Cnvolution Method - direct or fft . Available only for modwt.
	// SWT and DWT only use direct method.
	char ext[10]; // Signal Extension - sym or per
	char thresh[20]; // thresholding - soft or hard
	char level[10]; // Noise Estimation level - first or all
	char dmethod[20]; //Denoising Method
	// EBayes Parameters
	char prior[20];// laplace or cauchy
	char ebthresh[20];// One of median, mean, hard or soft. Default "median" calculates postmedian threshold
	int uthresh; // 1 - adjust threshold for standard deviation , 0 - keep weight between [0,1] . Default 1
	double scalefac;// scale factor. Used only if Laplace prior is used. Default value is 0.5
	// Set double *a in ebayesthresh function to NULL if you want it to be estimated.
	int bayesfac; // bayes factor threshold is calculated instead of posterior median function if bayesfac is 1
	int isotone;// use weighted least squares monotone regression to calculate EBayes weights if isotone is 1. Default 0
	int stabadjustment;// Set to 1 . To-Do list : A more flexible implementation that allows more values of std dev

```

### wdenoise Functions

```
    setWDenoiseMethod(wdenoise_object obj, const char *dmethod);// Set Thresholding method. One of 
    //"sureshrink", "visushrink", "minimaxshrink", "modwtshrink", "fdrshrink", "neighcoeffshrink", "neighblockshrink", 
    //"blockthreshshrink", "ebayesshrink"

    setWDenoiseWTMethod(wdenoise_object obj, const char *wmethod);// wmethod is either "dwt" (decimated) or "swt" 
    //(undecimated)

    setWDenoiseWTExtension(wdenoise_object obj, const char *extension);// "per" or "sym" extensions. Default "sym"

    setWDenoiseParameters(wdenoise_object obj, const char *thresh,const char *level);
    // thresh -> Thresholding Method - "soft" or "hard"
    // level -> Set Noise estimation at the "first" level or at "all" levels

    setWDenoiseEbayesParameters(wdenoise_object obj, const char *prior,const char *ebthresh,int *bayesfac, int 
    *isotone,int *universalthresh);
    // EBayesThresholding Parameters
    // prior -> Only two priors are acceptable - "laplace" or "cauchy". Default laplace
    // ebthresh -> Only four thresholds are acceptable - "median", "mean", "hard" or "soft". Default "median"
    // Default values for bayesfac, isotone and uthresh are set at 0,0 and 1 . You shouldn't change them unless you know 
    // exactly what you are doing. 
    // For example if you want to change prior to cauchy with soft thresholding, do it by calling
    // setWDenoiseEbayesParameters("cauchy","soft",NULL,NULL,NULL);

    setWDenoiseEbayesScale(wdenoise_object obj, double *scalefac);

    setWDenoiseQval(wdenoise_object obj,double qval);// qval for fdrshrink

    wdenoise_free(wdenoise_object object);

```