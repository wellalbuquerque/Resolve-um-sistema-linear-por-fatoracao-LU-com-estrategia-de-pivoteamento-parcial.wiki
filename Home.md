Welcome to the Resolve-um-sistema-linear-abaixo-atrav-s-da-fatora-o-LU-com-estrat-gia-de-pivoteamento-parcial wiki!
For Latex use this script:

# Conect your Google Drive in Colab to avoid this errors like this:
#"[Errno 2] No such file or directory: '/content/drive/MyDrive/Colab Notebooks/'/content"
%cd /content/drive/MyDrive/Colab Notebooks/
# Command to enter the directory of the driver %cd seu /diretorio/Colab Notebooks/

#Install Latex.
!sudo apt-get install texlive-xetex texlive-fonts-recommended texlive-generic-recommended

!jupyter nbconvert --to html Res_LU_final.ipynb

#Convert and extension *.ipynb and export from for html and PDF and save in your Google Drive!!!
!jupyter nbconvert --to pdf Res_LU_final.ipynb


