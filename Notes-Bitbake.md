(1)  
bitbake systemd -c cleanall
(2)  
bitbake systemd

// Update all included projects.  
repo sync

// Temp löschen   
rm -rf build/tmp (state / sstate-cache)
