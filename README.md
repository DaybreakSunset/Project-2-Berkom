    loop = 'y'
    while loop == 'y':
        print("======================================| SIMULASI DEGRADASI BIOMATERIAL IN VIVO DAN REGENERASI JARINGAN TULANG |======================================")
        print("Data Biomaterial: \n1. PCL\n Memiliki laju degradasi paling lama, namun memiliki integritas struktural kecil\n2. PLA\n Memiliki laju degradasi medium, namun memiliki integritas struktural paling tinggi\n3. PLGA\n Memiliki laju degradasi paling tinggi dan integritas struktural cukup tinggi") #PCL PLA PLGA
        kdlist = [2*10**-2, 3*10**-2, 5*10**-1]
        nlist = [1, 1.5, 2]
        si0list = [25, 60, 50]
        diffmasslist = [1.158, 1.25, 1.385, 1.169]
        phtempfactorlist = [216, 175, 99]
        jenisproduksampinganlist = ["Asam 6-Hidroksikaproat", "Asam Laktat", "Asam Glikolat"]
        diffmass2 = 0
        biotype = input("Silahkan input jenis biomaterial ")
        if biotype == '1' or biotype == 'PCL' or biotype == 'pcl':
            kd = kdlist[0]
            n = nlist[0]
            si0 = si0list[0]
            phtempfactor = phtempfactorlist[0]
            diffmass = diffmasslist[0]
            jenisproduksampingan = jenisproduksampinganlist[0]
        elif biotype == '2' or biotype == 'PLA' or biotype == 'pla':
            kd = kdlist[1]
            n = nlist[1]
            si0 = si0list[1]
            phtempfactor = phtempfactorlist[1]
            jenisproduksampingan = jenisproduksampinganlist[1]
        else:
            kd = kdlist[2]
            n = nlist[2]
            si0 = si0list[2]
            phtempfactor = phtempfactorlist[2]
            diffmass = diffmasslist[2]
            diffmass = diffmasslist[2]
                diffmass2 = diffmasslist[3]
                jenisproduksampingan = jenisproduksampinganlist[2]
                jenisproduksampingan2 = jenisproduksampinganlist[1]
            initialmass = float(input("Silahkan input massa awal biomaterial (mg) "))
            time = int(input("Silahkan input durasi eksperimen (hari) "))
    
        def factorial(x):
            tempx = x
            x = 1
            while tempx > 1:
                x *= tempx
                tempx -= 1
            return int(x)
    
        e = 0
        for i in range(1000):
            e += 1/factorial(i)
    
        def ln(x):
            y = (x-1)/(x+1)
            z = 0
            for n in range(1000):
                z += (y**(2*n+1))/(2*n+1)
            return float(2*z)
    
        finalmass = (initialmass*(e**(-kd*time)))*(phtempfactor/(7.4*37))
    
        if finalmass <= initialmass/100:
            biomaterialhabis = True
        else:
            biomaterialhabis = False
    
        si = si0*(finalmass/initialmass)**n
    
        massdegradation = ((initialmass-finalmass)/initialmass)*100
    
        sideproductmass = diffmass*(initialmass-finalmass)
        if diffmass2 != 0:
            sideproductmass2 = diffmass2*(initialmass-finalmass)
    
        lajuregen = float(input("Silahkan input laju regenerasi tulang (mg/hari) "))
        lajumassa = -kd*finalmass
    
        lajustruktur = lajuregen - lajumassa
        if lajustruktur >= 0:
            regenerasiaman = True
        else:
            regenerasiaman = False
    
        print(f"Output:\nMassa akhir: {finalmass} mg\nIntegritas Struktural: {si} mPa")
        if diffmass2 == 0:
            print(f"Massa produk sampingan ({jenisproduksampingan}): {sideproductmass} mg")
        else:
            print(f"Massa produk sampingan ({jenisproduksampingan}, {jenisproduksampingan2}): {sideproductmass}, {sideproductmass2} mg")
        if biomaterialhabis == True:
            sisadurasi = "Null (Biomaterial habis)"
        else:
            sisadurasi = -ln((initialmass/100)/finalmass)/kd
        print(f"Sisa durasi biomaterial: {sisadurasi} hari")
        print(f"Degradasi massa: {massdegradation}%")
        if regenerasiaman == True:
            print("Tulang akan beregenerasi lebih CEPAT dari degradasi biomaterial, sehingga proses regenerasi tulang AMAN")
        else:
            print("Tulang akan beregenerasi lebih LAMBAT dari degradasi biomaterial, sehingga proses regenerasi tulang TIDAK AMAN")
    
        loop = str(input("Apakah ingin mengulang? (y/n) "))
    print("Terimakasih telah menggunakan program kami")
