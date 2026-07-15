-- 1. 管理员表
CREATE TABLE `admin` (
  `admin_id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '管理员主键ID',
  `username` VARCHAR(30) NOT NULL COMMENT '登录账号',
  `password_hash` VARCHAR(255) NOT NULL COMMENT '登录密码哈希(加密存储)',
  `real_name` VARCHAR(50) NOT NULL COMMENT '管理员姓名',
  `role` TINYINT NOT NULL DEFAULT 1 COMMENT '权限 1普通管理员 2超级管理员',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`admin_id`),
  UNIQUE KEY `idx_username` (`username`),
  CHECK (`role` IN (1,2))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='系统管理员信息表';

-- 2. 图书分类表
CREATE TABLE `category` (
  `category_id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '分类主键',
  `category_name` VARCHAR(50) NOT NULL COMMENT '分类名称',
  `remark` VARCHAR(200) DEFAULT '' COMMENT '分类备注说明',
  PRIMARY KEY (`category_id`),
  UNIQUE KEY `idx_category_name` (`category_name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='图书分类表';

-- 3. 读者信息表
CREATE TABLE `reader` (
  `reader_id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '读者主键ID',
  `name` VARCHAR(50) NOT NULL COMMENT '读者姓名',
  `stu_no` VARCHAR(50) NOT NULL COMMENT '学生学号/读者编号',
  `phone` VARCHAR(20) DEFAULT NULL COMMENT '联系手机号',
  `max_borrow_num` INT NOT NULL DEFAULT 5 COMMENT '最大可借图书数量',
  `register_time` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '注册时间',
  PRIMARY KEY (`reader_id`),
  UNIQUE KEY `idx_stu_no` (`stu_no`),
  UNIQUE KEY `idx_phone` (`phone`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='读者信息表';

-- 4. 图书信息表
CREATE TABLE `book` (
  `book_id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '图书主键ID',
  `book_name` VARCHAR(200) NOT NULL COMMENT '图书名称',
  `author` VARCHAR(100) DEFAULT '' COMMENT '作者名称',
  `isbn` VARCHAR(20) NOT NULL COMMENT '图书ISBN编号 (规范化后存储)',
  `category_id` BIGINT UNSIGNED NOT NULL COMMENT '所属分类ID',
  `total_store` INT NOT NULL DEFAULT 1 COMMENT '图书总库存',
  `available_store` INT NOT NULL DEFAULT 1 COMMENT '当前可借阅库存',
  `publish_time` DATE DEFAULT NULL COMMENT '出版日期',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`book_id`),
  UNIQUE KEY `idx_isbn` (`isbn`),
  KEY `idx_category` (`category_id`),
  FULLTEXT KEY `ft_book_name_author` (`book_name`, `author`),
  CONSTRAINT `fk_book_category` FOREIGN KEY (`category_id`) REFERENCES `category`(`category_id`) ON DELETE RESTRICT ON UPDATE CASCADE,
  CHECK (`available_store` >= 0),
  CHECK (`available_store` <= `total_store`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='图书信息表';

-- 5. 借阅记录表
CREATE TABLE `borrow` (
  `borrow_id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '借阅记录主键',
  `reader_id` BIGINT UNSIGNED NOT NULL COMMENT '读者ID',
  `book_id` BIGINT UNSIGNED NOT NULL COMMENT '图书ID',
  `borrow_time` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '借书时间',
  `deadline_time` DATETIME NOT NULL COMMENT '归还截止时间',
  `return_time` DATETIME DEFAULT NULL COMMENT '实际归还时间',
  `is_overdue` TINYINT NOT NULL DEFAULT 0 COMMENT '是否逾期 0未逾期 1已逾期',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`borrow_id`),
  KEY `idx_reader` (`reader_id`),
  KEY `idx_book` (`book_id`),
  KEY `idx_reader_book` (`reader_id`,`book_id`), -- keep composite for common query
  KEY `idx_return_time` (`return_time`),
  KEY `idx_is_overdue` (`is_overdue`),
  CONSTRAINT `fk_borrow_reader` FOREIGN KEY (`reader_id`) REFERENCES `reader`(`reader_id`) ON DELETE RESTRICT ON UPDATE CASCADE,
  CONSTRAINT `fk_borrow_book` FOREIGN KEY (`book_id`) REFERENCES `book`(`book_id`) ON DELETE RESTRICT ON UPDATE CASCADE,
  CHECK (`is_overdue` IN (0,1))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='图书借阅记录表';
