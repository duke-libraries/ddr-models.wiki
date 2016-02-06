*A generic container of 0-n objects related to 1 object*

Item, Collection

    has_many :related_sets # Sets

Set

    belongs_to :related_object # Item, Collection

    has_many :members # any object

Ddr::Models::Base

    has_many :set_memberships # Sets