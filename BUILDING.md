# preparing

mkdir -p /opt/dev-tools/esp32/esp-idf-espsdr
cd /opt/dev-tools/esp32/esp-idf-espsdr
git init
git remote add origin https://github.com/espressif/esp-idf.git
git fetch --depth 1 origin 25fe69f946311abdaf9ad56591f25fedbc20ac98
git checkout --detach FETCH_HEAD
git submodule update --init --recursive --depth 1
./install.sh esp32c5

# building

source /opt/dev-tools/esp32/esp-idf-espsdr/export.sh
idf.py set-target esp32c5  # First build only
idf.py build

# flashing

idf.py -p /dev/ttyACM0 flash monitor

