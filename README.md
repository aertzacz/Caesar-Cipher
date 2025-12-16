# Caesar-Cipher
"""
Caesar Cipher Encryption/Decryption Program
โปรแกรมเข้ารหัสและถอดรหัสซีซาร์ (เลื่อนอักษร)
"""

import sys

def display_welcome():
    """แสดงหน้าต้อนรับโปรแกรม"""
    print("╔══════════════════════════════════════════════════════════╗")
    print("║               CAESAR CIPHER PROGRAM                     ║")
    print("║         โปรแกรมเข้ารหัสและถอดรหัสซีซาร์                ║")
    print("╠══════════════════════════════════════════════════════════╣")
    print("║  กฎการเข้ารหัส:                                         ║")
    print("║  1. เข้ารหัสเฉพาะอักษรภาษาอังกฤษ (A-Z, a-z)            ║")
    print("║  2. ตัวพิมพ์ใหญ่จะถูกแปลงเป็นพิมพ์เล็กในผลลัพธ์         ║")
    print("║  3. อักษรที่ไม่ใช่ภาษาอังกฤษคงรูปเดิม                   ║")
    print("╚══════════════════════════════════════════════════════════╝")
    print()


def get_operation():
    """ให้ผู้ใช้เลือกการดำเนินการ"""
    print("⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯")
    print("เลือกการดำเนินการ:")
    print("  📝 enc  - Encryption (เข้ารหัส)")
    print("  📝 dec  - Decryption (ถอดรหัส)")
    
    while True:
        choice = input("กรุณาเลือก (enc/dec): ").lower().strip()
        
        if choice in ['enc', 'encryption', 'e']:
            return 'enc'
        elif choice in ['dec', 'decryption', 'd']:
            return 'dec'
        else:
            print("⚠️  กรุณาพิมพ์ 'enc' หรือ 'dec' เท่านั้น")


def get_user_input(operation):
    """รับข้อมูลจากผู้ใช้"""
    print("\n⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯")
    
    # แสดงข้อความตามการดำเนินการ
    if operation == 'enc':
        text_prompt = "📝 กรุณาป้อน Plaintext (ข้อความต้นฉบับ): "
    else:  # dec
        text_prompt = "📝 กรุณาป้อน Ciphertext (ข้อความลับ): "
    
    text = input(text_prompt)
    
    # รับ key
    while True:
        key_input = input("🔑 กรุณาป้อน Key (จำนวนเต็มบวก): ")
        
        if key_input.isdigit():
            key = int(key_input)
            if key >= 0:
                break
            else:
                print("⚠️  กรุณาป้อนตัวเลขที่มากกว่าหรือเท่ากับ 0!")
        else:
            print("⚠️  กรุณาป้อนตัวเลขเท่านั้น!")
    
    return text, key


def caesar_cipher(text, key, operation='enc'):
    """
    ฟังก์ชันเข้ารหัส/ถอดรหัส Caesar Cipher
    
    Parameters:
        text (str): ข้อความต้นฉบับหรือข้อความลับ
        key (int): จำนวนการเลื่อน
        operation (str): 'enc' หรือ 'dec'
    
    Returns:
        str: ข้อความที่ผ่านการประมวลผล
    """
    result = ""
    
    # ถ้าเป็น decryption ใช้ key เป็นลบ (เลื่อนกลับ)
    if operation == 'dec':
        key = -key
    
    for character in text:
        # กรณี 1: ตัวพิมพ์ใหญ่ (A-Z)
        if 'A' <= character <= 'Z':
            lower_char = character.lower()
            position = ord(lower_char) - ord('a')
            new_position = (position + key) % 26
            encrypted_char = chr(new_position + ord('a'))
            result += encrypted_char
        
        # กรณี 2: ตัวพิมพ์เล็ก (a-z)
        elif 'a' <= character <= 'z':
            position = ord(character) - ord('a')
            new_position = (position + key) % 26
            encrypted_char = chr(new_position + ord('a'))
            result += encrypted_char
        
        # กรณี 3: อื่นๆ
        else:
            result += character
    
    return result


def display_result(operation, original_text, key, result_text):
    """แสดงผลลัพธ์"""
    print("\n" + "═" * 60)
    print("📊 ผลลัพธ์การประมวลผล")
    print("═" * 60)
    
    if operation == 'enc':
        print(f"🔒 การดำเนินการ: Encryption (เข้ารหัส)")
        print(f"📝 Plaintext:    {original_text}")
        print(f"🔑 Key:          {key}")
        print(f"🔒 Ciphertext:   {result_text}")
    else:  # dec
        print(f"🔓 การดำเนินการ: Decryption (ถอดรหัส)")
        print(f"🔒 Ciphertext:   {original_text}")
        print(f"🔑 Key:          {key}")
        print(f"📝 Plaintext:    {result_text}")
    
    print("═" * 60)
    
    # แสดงตารางการเลื่อน (เฉพาะ encryption)
    if operation == 'enc':
        print("\n📋 ตารางการเลื่อนอักษร (ตัวอย่าง):")
        print("   a b c d e f g h i j k l m n o p q r s t u v w x y z")
        print("   ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓")
        
        shifted_line = "   "
        for i in range(26):
            original_char = chr(ord('a') + i)
            shifted_char = caesar_cipher(original_char, key, 'enc')
            shifted_line += shifted_char + " "
        
        print(shifted_line)


def run_example():
    """รันตัวอย่างการใช้งาน"""
    print("\n🧪 ตัวอย่างการใช้งาน:")
    
    # ตัวอย่าง encryption
    print("\n1. Encryption (เข้ารหัส):")
    test_cases_enc = [
        ("hello888 world!", 5, "mjqqt888 btwqi!"),
        ("DDD!", 555, "mmm!"),
        ("python123", 3, "sbwkrq123"),
    ]
    
    for text, key, expected in test_cases_enc:
        result = caesar_cipher(text, key, 'enc')
        status = "✅" if result == expected else "❌"
        print(f"   {status} '{text}' (key={key}) → '{result}'")
    
    # ตัวอย่าง decryption
    print("\n2. Decryption (ถอดรหัส):")
    test_cases_dec = [
        ("mjqqt888 btwqi!", 5, "hello888 world!"),
        ("mmm!", 555, "ddd!"),
        ("sbwkrq123", 3, "python123"),
    ]
    
    for text, key, expected in test_cases_dec:
        result = caesar_cipher(text, key, 'dec')
        status = "✅" if result == expected else "❌"
        print(f"   {status} '{text}' (key={key}) → '{result}'")


def ask_to_continue():
    """ถามผู้ใช้ว่าต้องการทำงานต่อหรือไม่"""
    while True:
        print("\n⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯")
        choice = input("🔄 ต้องการประมวลผลข้อความอื่นหรือไม่? (y/n): ").lower()
        
        if choice in ['y', 'yes', 'ใช่', 'ย']:
            return True
        elif choice in ['n', 'no', 'ไม่', 'น']:
            return False
        else:
            print("⚠️  กรุณาพิมพ์ 'y' หรือ 'n' เท่านั้น")


def main():
    """ฟังก์ชันหลักของโปรแกรม"""
    # แสดงหน้าต้อนรับ
    display_welcome()
    
    # รันตัวอย่าง
    run_example()
    
    # เริ่มโปรแกรมหลัก
    print("\n🚀 เริ่มโปรแกรมเข้ารหัส/ถอดรหัส")
    
    while True:
        try:
            # เลือกการดำเนินการ
            operation = get_operation()
            
            # รับข้อมูลจากผู้ใช้
            text, key = get_user_input(operation)
            
            # ประมวลผล (เข้ารหัสหรือถอดรหัส)
            result = caesar_cipher(text, key, operation)
            
            # แสดงผลลัพธ์
            display_result(operation, text, key, result)
            
            # ถามว่าต้องการทำงานต่อหรือไม่
            if not ask_to_continue():
                break
                
        except KeyboardInterrupt:
            print("\n\n⚠️  ผู้ใช้ยกเลิกการทำงาน")
            break
        except Exception as e:
            print(f"\n❌ เกิดข้อผิดพลาด: {e}")
    
    # จบโปรแกรม
    print("\n" + "═" * 60)
    print("👋 ขอบคุณที่ใช้โปรแกรมเข้ารหัส Caesar Cipher")
    print("═" * 60)


if __name__ == "__main__":
    main()
