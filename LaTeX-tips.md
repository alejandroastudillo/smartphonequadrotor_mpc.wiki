### Figures with Matlab2Tikz

To install the Matlab2Tikz library, just follow the installation instructions in the [Matlab2Tikz GitHub](https://github.com/matlab2tikz/matlab2tikz).

The easiest way to use the Matlab2Tikz library is with the custom function `save_figure`. 

Just create an empty script, copy the following code, paste it in the script, and save it as `save_figure.m`. This script must be placed in the working directory of MATLAB, or you can include it into the MATLAB path.
```matlab
function save_figure(fig_handle,fig_name)
%SAVE_FIGURE Saves any matlab figure in FIG, EPS, PNG or TIKZ format
    % Save figure as FIG file
	savefig(fig_handle,strcat('fig_',fig_name,'.fig'));
    % Save figure as EPS file
        saveas(fig_handle,strcat('fig_',fig_name,'.eps'));    
    % Save figure as PNG file
        saveas(fig_handle,strcat('fig_',fig_name,'.png'));   
    % Save figure as tikz file
        cleanfigure('handle',fig_handle); 
matlab2tikz('figurehandle',fig_handle,'filename',strcat('fig_',fig_name,'.tex'),'showInfo',false,'showWarnings',false);
end
```

To use this function, you just need to assign a handle (for example `my_fig`) when you are creating a figure, and then call the function `save_figure(my_fig,'custom_name')` where `'custom_name'` is the name you want to assign to the files created as: `fig_custom_name.fig, fig_custom_name.eps, fig_custom_name.png, fig_custom_name.tex`. For example: 
```matlab
    my_fig = figure(1);
    plot(x,y);

    save_figure(my_fig,'custom_name');
```
Here is an example of how to use the generated Tikz figure (in `fig_custom_name.tex`) from LaTeX:
```tex
	\documentclass{article}
	
	\usepackage{pgfplots}
	\pgfplotsset{compat=newest}
	  %% the following commands are needed for some matlab2tikz features
	\usetikzlibrary{plotmarks}
	\usetikzlibrary{arrows.meta}
	\usepgfplotslibrary{patchplots}
	\usepackage{grffile}
	\usepackage{amsmath}
	\usepackage{tikz}
	\usepackage[utf8]{inputenc}
	\usepackage{pgfgantt}
	\usepackage{pdflscape}
	\pgfplotsset{plot coordinates/math parser=true}
	
	  %% you may also want the following commands
	  %\pgfplotsset{plot coordinates/math parser=false}
	  %\newlength\figureheight
	  %\newlength\figurewidth
	
	\begin{document}
		\begin{figure}
			\centering
			\input{fig_custom_name.tex}
			\caption{ My first matlab2tikz figure }
			\label{fig:myfirstfig}
		\end{figure}
	
	\end{document}
```