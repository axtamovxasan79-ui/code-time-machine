# code-time-machine

Git omboridagi commit tarixi va o'zgargan fayllarni ko'rsatuvchi kichik tahlil vositasi.

## Ishlatish
```bash
python time_machine.py C:\yul\loyiha-papkasi

*Tekshirish:* `CODE-TIME-MACHINE` papkasi ichida `README.md` fayli paydo bo'ladi va yorlig'ida saqlanmagan nuqta/chiziq qolmaydi.

### 2-fayl: `time_machine.py` (asosiy Python kodi fayli)

1. Yana `CODE-TIME-MACHINE` ustida **New File** (`+`) belgisini bosing.
2. Fayl nomini aynan **`time_machine.py`** deb yozing va `Enter` bosing.
3. Ochilgan `time_machine.py` oynasining **ichiga** faqat quyidagi Python kodini qo'ying va saqlang (`Ctrl + S`):

```python
import subprocess
import sys
from pathlib import Path


def show_history(repo_path: str, limit: int = 10) -> None:
    target = Path(repo_path).resolve()
    if not (target / ".git").exists():
        print(f"Xato: '{target}' ichida .git papkasi topilmadi.")
        return

    cmd = [
        "git",
        "-C",
        str(target),
        "log",
        f"-n{limit}",
        "--stat",
        "--date=short",
        "--pretty=format:%h | %ad | %an | %s",
    ]
    result = subprocess.run(cmd, capture_output=True, text=True, encoding="utf-8", errors="replace")

    if result.returncode != 0:
        print("Git log o'qishda xatolik:", result.stderr.strip())
        return

    print(f"=== CODE TIME MACHINE: {target.name} ===\n")
    print(result.stdout.strip() or "Hali commitlar mavjud emas.")


if __name__ == "__main__":
    path_arg = sys.argv[1] if len(sys.argv) > 1 else "."
    show_history(path_arg)
