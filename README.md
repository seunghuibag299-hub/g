import os
import sys
import math
import pygame

pygame.init()

BASE_DIR = os.path.dirname(os.path.abspath(__file__))

# ================= 여기 숫자만 바꿔서 조절하세요 =================
BOX_WIDTH_RATIO = 0.72     # 말풍선 최대 가로 (화면 너비의 72%)
BOX_MAX_HEIGHT_RATIO = 0.32  # 말풍선 최대 세로 (화면 높이의 32%)
CHAR_HEIGHT_RATIO = 0.45   # 캐릭터 키 (화면 높이의 45%)
GROUND_GAP = 0.01          # 캐릭터 발과 말풍선 위쪽 사이 간격 (화면 높이의 1%)
TEXT_SIZE_RATIO = 0.045    # 글자 크기 (화면 높이의 4.5%)
# ================================================================

# ---------------- 이미지 ----------------
_bg_raw = pygame.image.load(os.path.join(BASE_DIR, "background.png"))
WIDTH, HEIGHT = _bg_raw.get_size()
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("모여봐요 무 찾기")
clock = pygame.time.Clock()

background = _bg_raw.convert()
character = pygame.image.load(os.path.join(BASE_DIR, "character.png")).convert_alpha()
dialogue_box = pygame.image.load(os.path.join(BASE_DIR, "dialogue_box.png")).convert_alpha()
fail_character = pygame.image.load(os.path.join(BASE_DIR, "fail_character.png")).convert_alpha()
success_img = pygame.image.load(os.path.join(BASE_DIR, "success_item.png")).convert_alpha()

def trim(img):
    """이미지 주변의 투명한 여백을 잘라냄 (여백 때문에 떠 보이는 걸 막아요)"""
    rect = img.get_bounding_rect()
    return img.subsurface(rect).copy() if rect.width and rect.height else img

def scale_to_height(img, h):
    w = int(img.get_width() * h / img.get_height())
    return pygame.transform.smoothscale(img, (w, int(h)))

def scale_to_width(img, w):
    h = int(img.get_height() * w / img.get_width())
    return pygame.transform.smoothscale(img, (int(w), h))

# 말풍선: 여백 자르고 화면 아래 가운데
dialogue_box = trim(dialogue_box)
_scale = min(WIDTH * BOX_WIDTH_RATIO / dialogue_box.get_width(),
             HEIGHT * BOX_MAX_HEIGHT_RATIO / dialogue_box.get_height())
dialogue_box = pygame.transform.smoothscale(
    dialogue_box, (int(dialogue_box.get_width() * _scale), int(dialogue_box.get_height() * _scale)))
BOX_RECT = dialogue_box.get_rect(midbottom=(WIDTH // 2, HEIGHT - int(HEIGHT * 0.03)))

# 글자가 들어갈 안쪽 영역 (위쪽은 말풍선에 그려진 이름표 자리만큼 더 비움)
TEXT_RECT = pygame.Rect(
    BOX_RECT.left + BOX_RECT.width * 0.08,
    BOX_RECT.top + BOX_RECT.height * 0.25,
    BOX_RECT.width * 0.84,
    BOX_RECT.height * 0.58,
)

# 캐릭터: 말풍선 바로 위에 서도록 (말풍선이 캐릭터를 가리지 않게)
GROUND_Y = BOX_RECT.top - int(HEIGHT * GROUND_GAP)
item_space = HEIGHT * 0.17                      # 머리 위 선물 들어갈 자리
char_h = min(HEIGHT * CHAR_HEIGHT_RATIO, GROUND_Y - item_space)
character = scale_to_height(trim(character), char_h)
fail_character = scale_to_height(trim(fail_character), char_h)

# 선물 아이템
item_size = int(HEIGHT * 0.13)
success_img = scale_to_width(trim(success_img), item_size)

# ---------------- 글꼴 ----------------
text_px = max(18, int(HEIGHT * TEXT_SIZE_RATIO))
font_path = os.path.join(BASE_DIR, "font.ttf")
if os.path.exists(font_path):
    font = pygame.font.Font(font_path, text_px)
else:
    font = pygame.font.SysFont("malgungothic", text_px, bold=True)

TEXT_COLOR = (100, 75, 45)
ARROW_COLOR = (250, 185, 20)    # ▼ 노란색

# ---------------- 대사 ----------------
# \n 을 넣으면 그 자리에서 줄이 바뀌어요 (사진처럼 2~3줄 추천)
success_dialogues = [
    "우와~! 정말 대단하세요!\n잃어버린 무를 하나도 빠짐없이\n전부 찾아주셨네요!",
    "덕분에 올해 무 장사도\n걱정 없겠어요~",
    "감사의 의미로\n작은 선물을 준비했어요!\n자, 받아 주세요~",
    "정말 정말 고마워요~!\n또 놀러 와 주세요!",
]

fail_dialogues = [
    "어머나...\n무를 모두 찾지는 못했군요...",
    "괜찮아요, 괜찮아!\n다음엔 꼭 찾을 수 있을 거예요~",
    "다시 한 번\n도전해 보지 않을래요?",
]

GIFT_LINE = 2  # 선물을 주는 대사 번호 (0부터 셈)

# ---------------- 그리기 도우미 ----------------
def wrap_lines(text):
    """\n 기준으로 나누고, 그래도 길면 말풍선 너비에 맞게 자동 줄바꿈"""
    result = []
    for part in text.split("\n"):
        line = ""
        for ch in part:
            if font.size(line + ch)[0] > TEXT_RECT.width:
                result.append(line)
                line = ch
            else:
                line += ch
        result.append(line)
    return result

def draw_dialogue(full_text, shown, t):
    screen.blit(dialogue_box, BOX_RECT)

    # 본문: 전체 줄 수로 세로 가운데 맞춤, 글자는 왼쪽 정렬
    lines = wrap_lines(full_text)
    line_h = int(font.get_linesize() * 1.15)
    y = TEXT_RECT.centery - line_h * len(lines) // 2
    left = TEXT_RECT.left
    remaining = shown
    for line in lines:
        part = line[:max(0, remaining)]
        remaining -= len(line)
        screen.blit(font.render(part, True, TEXT_COLOR), (left, y))
        y += line_h

    # 다 나오면 아래 가운데 노란 ▼ 콩콩
    if shown >= len(full_text.replace("\n", "")):
        cx = BOX_RECT.centerx
        cy = BOX_RECT.bottom - BOX_RECT.height * 0.10 + math.sin(t * 6) * 3
        s = text_px * 0.45
        pygame.draw.polygon(screen, ARROW_COLOR, [(cx - s, cy - s * 0.6), (cx + s, cy - s * 0.6), (cx, cy + s * 0.6)])

# ---------------- 결과 장면 ----------------
def show_result(success):
    """
    success=True  -> character가 축하하고 success_item을 줌
    success=False -> fail_character가 아쉬워함
    스페이스바 / 엔터 / 마우스 클릭으로 다음 대사
    """
    npc = character if success else fail_character
    lines = success_dialogues if success else fail_dialogues

    index, shown = 0, 0
    type_timer, total = 0.0, 0.0
    gift_timer = -1.0

    npc_rect = npc.get_rect(midbottom=(WIDTH // 2, GROUND_Y))   # 발이 땅에 닿게
    gift_start = (npc_rect.centerx + npc_rect.width * 0.3, npc_rect.centery)
    gift_end = (npc_rect.centerx, npc_rect.top - item_size * 0.7)

    while True:
        dt = clock.tick(60) / 1000
        total += dt
        length = len(lines[index].replace("\n", ""))

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                sys.exit()
            pressed = (
                (event.type == pygame.KEYDOWN and event.key in (pygame.K_SPACE, pygame.K_RETURN))
                or event.type == pygame.MOUSEBUTTONDOWN
            )
            if pressed:
                if shown < length:
                    shown = length
                elif index < len(lines) - 1:
                    index += 1
                    shown = 0
                else:
                    return

        # 타자 효과
        type_timer += dt
        while type_timer > 0.04 and shown < length:
            shown += 1
            type_timer -= 0.04

        if success and index >= GIFT_LINE and gift_timer < 0:
            gift_timer = 0.0
        if gift_timer >= 0:
            gift_timer += dt

        # ----- 그리기 -----
        screen.blit(background, (0, 0))

        # 성공이면 제자리에서 살짝 콩콩 (발이 땅에서 크게 안 떨어지게)
        hop = abs(math.sin(total * 5)) * 6 if success else 0
        screen.blit(npc, npc_rect.move(0, -hop))

        # 선물: 캐릭터 손에서 머리 위로 올라와 둥실둥실
        if gift_timer >= 0:
            p = min(gift_timer / 0.8, 1.0)
            ease = 1 - (1 - p) ** 3
            x = gift_start[0] + (gift_end[0] - gift_start[0]) * ease
            y = gift_start[1] + (gift_end[1] - gift_start[1]) * ease
            if p >= 1:
                y += math.sin(gift_timer * 3) * 6
                glow = pygame.Surface((item_size * 2, item_size * 2), pygame.SRCALPHA)
                alpha = 80 + int(math.sin(gift_timer * 4) * 35)
                pygame.draw.circle(glow, (255, 240, 150, alpha), (item_size, item_size), item_size)
                screen.blit(glow, glow.get_rect(center=(x, y)))
            screen.blit(success_img, success_img.get_rect(center=(x, y)))

        draw_dialogue(lines[index], shown, total)
        pygame.display.flip()

# ---------------- 실행 ----------------
if __name__ == "__main__":
    # 실제 게임에서는 무를 다 찾았는지에 따라 show_result(True / False)
    found_all = True
    show_result(found_all)
    show_result(not found_all)   # 실패 장면도 바로 확인
    pygame.quit()
