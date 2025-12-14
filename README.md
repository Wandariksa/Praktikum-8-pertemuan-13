# Praktikum-8-pertemuan-13

# Latihan 1


    try:
        num1 = float(input("Masukkan angka pertama: "))
        operator = input("Masukkan operator (+, -, *, /): ")
        num2 = float(input("Masukkan angka kedua: "))
    
          if operator == '+':
              result = num1 + num2
          elif operator == '-':
              result = num1 - num2
          elif operator == '*':
              result = num1 * num2
          elif operator == '/':
              if num2 == 0:
                  raise ZeroDivisionError
              result = num1 / num2
          else:
              raise Exception("Operator tidak valid")
    
          print(f"Hasil: {result}")

      except ValueError:
          print("Error: Masukkan angka yang valid.")
      except ZeroDivisionError:
          print("Error: Pembagian dengan nol tidak diperbolehkan.")
      except Exception as e:
          print(f"Error: {e}")



 <img width="1656" height="228" alt="Screenshot 2025-12-14 085047" src="https://github.com/user-attachments/assets/32a32ab4-74e3-4814-a1dd-42cf28d7e737" />



# Latihan 2


      nilai = [80, 90, 'A', 70, 100, 'B']
      total_nilai = 0
      jumlah_valid = 0

      for item in nilai:
          try:
              total_nilai += item
              jumlah_valid += 1
          except TypeError:
              # Melewati item yang bukan angka
              pass

        if jumlah_valid > 0:
          rata_rata = total_nilai / jumlah_valid
      else:
          rata_rata = 0

      print(f"Rata-rata dari data yang valid adalah: {rata_rata}")

      

<img width="1677" height="755" alt="Screenshot 2025-12-14 085209" src="https://github.com/user-attachments/assets/3eb67fbf-1e2a-47e4-81d6-4d9239ac0014" />

