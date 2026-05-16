<img width="663" height="790" alt="image" src="https://github.com/user-attachments/assets/9a2c2b8e-3ccc-4bcd-b1fb-16edde70bd01" />




Di challenge kali ini kita mendapatkan contract yg berisi logika sistem challenge kali ini

Berdasarkan analisis fungsi deposit, terdapat logika pemeriksaan kondisi berikut:Solidity
<img width="677" height="404" alt="image" src="https://github.com/user-attachments/assets/17aaefba-6b20-4524-901e-e3dfd09b9a30" />

Celah Keamanan (Vulnerability)Tipe data yang digunakan adalah uint256 (Unsigned Integer 256-bit). Variabel jenis ini memiliki batas nilai maksimum sebesar $2^{256} - 1$.Logika di atas mengharapkan nilai saldo baru (balances[msg.sender]) menjadi lebih kecil daripada nilai yang didepositokan (amount). Hal ini hanya bisa terjadi jika kita memicu fenomena Integer Overflow. Jika kita mengirimkan nilai deposit terbesar yang memenuhi kapasitas uint256, hasil penjumlahan akan melewati batas maksimum dan berputar kembali ke angka yang sangat kecil (mendekati 0).

untuk tools yg akan digunakan adalah "cast" bagian dari Foundry dibawah ini adalah command untuk meng installnya

curl -L https://foundry.paradigm.xyz | bash

foundryup

Setelah terinstall kita bisa menggunakannya

sebelum itu kita akan membuat hexadecimal dengan 64 karakter 

python3 -c "print('f'*64)" 

kita gunakan command itu untuk menghasilkan hexadecimal 64 karakter

setelah mendapatkan hexadecimal nya kita bisa langsung mengunakan command cast 

cast send "Bank Address" "deposit(uint256)" 0xffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff --rpc-url http://"Eth node address" --private-key "private key" --legacy

<img width="1913" height="151" alt="image" src="https://github.com/user-attachments/assets/bc4c4621-7a6a-4744-8708-0fa907185fa7" />

disini terdapat error dan ada kata "eth_estimateGas" berarti kita harus menggunakan gas limit

cast send "Bank Address" "deposit(uint256)" 0xffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff --rpc-url http://"Eth node address" --private-key "private key" --legacy --gas-limit 200000

Penggunaan angka 200.000 sebagai gas limit dalam perintah tersebut adalah langkah antisipasi (safety margin) agar transaksi dijamin berhasil masuk ke dalam tanpa terkena error Out of Gas

<img width="1915" height="578" alt="image" src="https://github.com/user-attachments/assets/458d6018-7667-454e-be1b-21452e7ea55b" />

Disni berhasil kita harus mengirim request ini sebanyak 2 kali agar terjadi overflow lalu kita cek di webnya apakah flagnya sudah ter reveal atau belum

nah disini flagnya sudah ketemu 

<img width="1116" height="905" alt="image" src="https://github.com/user-attachments/assets/f0f9d268-2626-46ae-8100-a1bbc3f1d5a9" />


