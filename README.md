# -_# --- ЛАБОРАТОРНА РОБОТА №2 ---

# --- ЗАВДАННЯ 1: Вектори та методи їх створення ---


# Базові типи
names_vec   <- c("Ihor", "Admin", "User")               # Character
numbers_vec <- c(10, 20, 30, 40.5)                      # Numeric
logic_vec   <- c(TRUE, FALSE, TRUE)                     # Logical

# Послідовності
simple_seq <- 1:15                                      # Оператор ":"
step_seq   <- seq(from = 0, to = 5, by = 0.5)           # Функція seq() з кроком

# Повторення
rep_vector <- rep(c(1, 2), times = 3)                   # Повторення всього вектора

# Конкатенація (об'єднання)
combined_data <- c(names_vec, numbers_vec)




# --- ЗАВДАННЯ 2: Матриці (Варіант 1) ---
# Обчислення виразу A + 3B та об'єднання матриць

A <- matrix(c(2, 1, -1, 
              1, 0, 3), nrow = 2, byrow = TRUE)

B <- matrix(c(-1, 2, 0, 
               1, 2, 1), nrow = 2, byrow = TRUE)

# Арифметична операція
matrix_result <- A + 3 * B

# Об'єднання матриць
row_joined <- rbind(A, B) # по рядках
col_joined <- cbind(A, B) # по стовпцях




# --- ЗАВДАННЯ 3: Масиви та Списки (Прикладна лінгвістика) ---

# Масив: порівняння частот голосних/приголосних у 2 мовах для 2 типів текстів
ling_array <- array(c(40, 60, 35, 65, 45, 55, 30, 70), dim = c(2, 2, 2))

# Список: детальна інформація про лінгвістичний об'єкт
word_entry <- list(
  lemma = "алгоритм",
  pos = "noun",
  syllables = 3,
  frequency = 0.0045
)




# --- ЗАВДАННЯ 4: Фактори (Прикладна лінгвістика) ---
# Категоріальні дані: рівні володіння мовою за шкалою CEFR

cefr_levels <- c("B1", "A2", "C1", "B2", "B1", "C1")
proficiency_factor <- factor(cefr_levels, 
                             levels = c("A1", "A2", "B1", "B2", "C1", "C2"),
                             ordered = TRUE)




# --- ЗАВДАННЯ 5: Data Frame (Прикладна лінгвістика) ---
# Таблиця порівняння мовних характеристик

languages_df <- data.frame(
  Language = c("Ukrainian", "English", "German", "French"),
  Speakers_Mln = c(45, 1500, 130, 275),
  Complexity_Index = c(8, 5, 9, 7),
  stringsAsFactors = FALSE
)




# --- ЗАВДАННЯ 6: Візуалізація датасету AirPassengers ---
# Коригування осі часу для відображення періоду 2000-2006 (згідно з вимогою)

# Використовуємо дані пасажирів, але зміщуємо часову шкалу
passengers_data <- as.numeric(AirPassengers)
# Беремо перші 84 місяці (7 років) і задаємо старт з 2000 року
ts_custom <- ts(passengers_data[1:84], start = 2000, frequency = 12)

# Побудова графіка
plot(ts_custom, 
     main = "Динаміка авіаперевезень (2000-2006)", 
     xlab = "Рік", 
     ylab = "Кількість пасажирів (тис.)", 
     col = "blue", 
     lwd = 2)

